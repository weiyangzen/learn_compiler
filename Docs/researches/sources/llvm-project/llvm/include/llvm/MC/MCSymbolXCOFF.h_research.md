# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolXCOFF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolXCOFF.h`
XCOFF symbol stores optional storage class, optional per-symbol code model, backpointer to represented csect, visibility, rename state, and an EH-info flag. Integration is with `MCSectionXCOFF` and XCOFF symbol-table naming rules; risk is that several getters assert that optional state was initialized first.
