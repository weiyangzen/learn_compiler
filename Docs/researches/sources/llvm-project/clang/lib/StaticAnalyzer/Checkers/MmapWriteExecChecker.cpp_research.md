# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MmapWriteExecChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MmapWriteExecChecker.cpp`
- Purpose: security checker for `mmap`/`mprotect` that warns when protection flags contain both write and execute bits.
- Important symbols/config: `MmapFn` and `MprotectFn` `CallDescription`s, `ProtRead`/`ProtWrite`/`ProtExec` mutable cached constants, `checkASTDecl()` macro-expands `PROT_*` from the preprocessor, and `checkPreCall()` inspects argument 2.
- Dependencies/integration: combines a translation-unit setup pass with path-sensitive call checking; uses `tryExpandAsInteger()` and only reports when the protection argument is a concrete integer.
- Risks/study notes: limited to constant-folded flags and defaults to hardcoded Linux/POSIX-like values if macros are unavailable. Symbolic flag combinations or wrapper APIs are out of scope.
