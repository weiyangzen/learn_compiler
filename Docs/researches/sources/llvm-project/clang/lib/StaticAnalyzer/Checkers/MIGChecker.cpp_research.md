# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MIGChecker.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MIGChecker.cpp`
- Purpose: implements a Mach Interface Generator calling-convention checker that detects deallocation of MIG-owned parameters on paths that return an error, which can yield caller-side double-deallocation/use-after-free.
- Important symbols: `Deallocators` is a `CallDescriptionMap<unsigned>` mapping known deallocation APIs to the consumed argument index; `ReleasedParameter` and `RefCountedParameters` are program-state traits; `getOriginParam` traces an `SVal` back to a top-frame parameter; `mayBeSuccess` treats `0` and `MIG_NO_REPLY` (`-305`) as non-error outcomes.
- Dependencies: path-sensitive call modeling (`CallDescription`, `CallEvent`, `CheckerContext`), AST attributes (`MIGServerRoutineAttr`), and generic call introspection via `AnyCall`.
- Integration role: `checkPostCall` marks when known destructor-like APIs consume a MIG parameter; `checkPreStmt<ReturnStmt>` and `checkEndFunction` both invoke `checkReturnAux` to catch error returns after such deallocation; registered as `MIGChecker`.
- Risks: coverage is intentionally narrow and only enforces one MIG rule; deallocator knowledge is hard-coded and incomplete by design; `checkReturnAux` relies on top-frame MIG entry detection and symbolic return reasoning, so unusual wrappers, blocks, or unsupported callees may evade detection.
- Study notes: reference-counted parameters are exempted once `os_ref_retain` is observed; superclass override lookup allows annotated base methods to mark derived methods as MIG server routines.
