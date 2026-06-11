# Research: sources/llvm-project/llvm/lib/TableGen/Error.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/TableGen/Error.cpp`
- Purpose: central TableGen diagnostic helpers, global source manager state, error counting, and fatal-exit behavior.
- Important symbols: globals `llvm::SrcMgr` and `llvm::ErrorsPrinted`; helper `PrintMessage`; note/warning/error/fatal wrappers overloaded for plain text, `SMLoc`, `Record`, and `RecordVal`; utility routines `CheckAssert` and `dumpMessage`.
- Dependencies: `SourceMgr`, `WithColor`, `Signals`, `Record`/`RecordVal`, and `Init` subclasses like `IntInit`/`StringInit`.
- Integration role: all TableGen parsing/backends can report through these helpers; `ErrorsPrinted` is later consulted by `Main.cpp` to determine exit status and whether to keep output files.
- Risks/study notes: diagnostics are anchored in global mutable state, not passed context, which is why other code has to preserve/transfer `SrcMgr`. `fatal_exit()` runs interrupt handlers before `std::exit(1)`, so fatal diagnostics may trigger cleanup side effects.
