# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StreamChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StreamChecker.cpp`
- Purpose: path-sensitive model for `FILE *` APIs; tracks open/close/failure, stream error flags, EOF/error transitions, indeterminate file position, and leak/use-after-close diagnostics.
- Important symbols/configuration: `StreamErrorState`, `StreamState`, `StreamMap` program-state map, `FnDescription`/`CallDescriptionMap`, `StreamOperationEvaluator`, bug types for null stream, closed stream, open failure, illegal `whence`, EOF misuse, indeterminate position, and leaks. Checker options: `PedanticMode` and `TestMode`.
- Dependencies: heavy use of analyzer state/constraint APIs, `CallEvent`, `CheckerContext`, `NoOwnershipChangeVisitor`, AST matchers for leak-path notes, macro expansion via `tryExpandAsInteger`, and std stream declaration discovery from TU.
- Integration role: hooks `PreCall`, `eval::Call`, `DeadSymbols`, `PointerEscape`, and TU AST traversal. Models a large libc stream surface (`fopen`, `freopen`, `fread`, `fseek`, `fflush`, `feof`, etc.) and injects precise return-value/state branches.
- Risks: modeling is intentionally approximate in places (`fscanf`, `fseek` failure semantics, EOF/error coalescing, pointer escape optimism). `fflush(NULL)` clears tracked error states for all streams. Unknown or escaped streams stop being modeled, which suppresses later diagnostics.
- Study notes: `FnDescriptions` is the dispatch table to read first. `ensure*` helpers gate diagnostics. Leak reporting relies on walking predecessor nodes to find acquisition sites and uses custom visitors for notes.
