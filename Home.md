### Simplified customized key sequencer

This demonstrates how you can add behaviors to the HotPhraseManagerForWinForms and KeySequence classes. In this case, adding a number of backspace keys to send before sending a string equal to the name of the key sequence.

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows.Forms;
using NHotPhrase.Keyboard;
using NHotPhrase.Phrase;
using NHotPhrase.WindowsForms;

namespace NHotPhrasePackageDemos
{

    public partial class Form1 : Form
    {
        public CustomPhraseManager Manager { get; set; } = new();
        public Form1()
        {
            SetupHotPhrases();
            WindowState = FormWindowState.Minimized;
        }

        public void SetupHotPhrases()
        {
            Manager.AddOrReplace("your.name@gmail.com", 3, PKey.CapsLock, PKey.W, PKey.R, PKey.G);
            Manager.AddOrReplace("yourname@hotmail.com", 1, PKey.CapsLock, PKey.CapsLock, PKey.H);
            Manager.AddOrReplace("9876 Somewhere Avenue", 3, PKey.CapsLock, PKey.W, PKey.R, PKey.A);
        }
    }

    public class CustomKeySequence : KeySequence
    {
        public int BackspaceCount { get; set; }

        public CustomKeySequence(string name, List<PKey> keys, EventHandler<PhraseEventArguments> hotPhraseEventArgs, int backspaceCount) : base(name, keys, hotPhraseEventArgs)
        {
            if (backspaceCount < 0)
                backspaceCount = 0;
            BackspaceCount = backspaceCount;
        }
    }

    public class CustomPhraseManager : HotPhraseManagerForWinForms
    {
        public void OnExpandToNameOfTrigger(object sender, PhraseEventArguments e)
        {
            var customKeySequence = (CustomKeySequence) e.State.KeySequence;
            SendBackspaces(customKeySequence.BackspaceCount);
            SendString(e.Name);
        }

        public void AddOrReplace(string name, int backspaceCount, params PKey[] keys)
        {
            var  customKeySequence = new CustomKeySequence(name, keys.ToList(), OnExpandToNameOfTrigger, backspaceCount);
            Keyboard.AddOrReplace(customKeySequence);
        }
    }
}
```