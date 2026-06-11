# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocSizeofChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocSizeofChecker.cpp`
- Purpose: AST-only checker that finds `malloc`/`calloc`/`realloc` results converted to pointer types whose allocation-size `sizeof(...)` operand does not match the destination pointee type.
- Important symbols: `CastedAllocFinder` records casted allocation calls and their context; `SizeofFinder` extracts `sizeof` uses from integral arguments; `typesCompatible()` and `compatibleWithArrayType()` implement relaxed matching rules for pointers and arrays.
- Dependencies/integration: runs as `check::ASTCodeBody`, uses direct-callee name matching on `malloc`/`calloc`/`realloc`, and emits `EmitBasicReport` diagnostics in `UnixAPI`.
- Risks/study notes: deliberately narrow heuristic. It only handles direct calls, integral arguments containing exactly one `sizeof`, and explicit casts or variable initializers visible in the AST; wrappers, multi-`sizeof` expressions, and macro-heavy forms are mostly ignored.
