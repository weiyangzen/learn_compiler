# Research: sources/llvm-project/clang/include/clang/Sema/SemaAVR.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaAVR.h`
- Purpose: minimal AVR target hook for semantic handling of target attributes.
- Important symbols: `handleInterruptAttr` and `handleSignalAttr`.
- Dependencies: inherits from `SemaBase` and only needs forward-declared `Decl`/`ParsedAttr`.
- Integration/risk/study notes: this is a very thin adapter; most interesting behavior is in implementation and diagnostics policy, not visible here.
