# Research: sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFStreamer.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFStreamer.h`
COFF streamer specializes object emission with COFF symbol definitions, storage class/type directives, SafeSEH, section-relative/image-relative encodings, common symbols, weak refs, `.ident`, Windows EH handler data, CG profile entries, and finish-time work. The class also tracks a current symbol while emitting symbol definitions, so ordering/state bugs are a likely study focus.
