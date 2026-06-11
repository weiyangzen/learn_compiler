# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerContext.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerContext.cpp`
- Purpose: implements helper queries exposed to path-sensitive checkers.
- Important symbols:
  - `getCalleeDecl`, `getCalleeName`, `getDeclDescription`: convenience wrappers over call expressions/declarations.
  - `isCLibraryFunction(...)`: identifies libc-style functions via builtin metadata, declaration context (`TU` or `std` namespace), visibility, and a few name-shape rules.
  - `isHardenedVariantOf(...)`: exact matcher for `__foo_chk` / `__builtin___foo_chk`.
  - `getMacroNameOrSpelling(...)`: returns immediate macro name for macro locations, spelling otherwise.
  - `isGreaterOrEqual`, `isNegative`: symbolic comparison helpers built on `evalComparison`.
- Dependencies: `Builtins`, `Lexer`, `ProgramState`/`SValBuilder`, `FunctionDecl`, AST/decl APIs.
- Integration role: reusable checker-side utilities, especially for call classification and simple constraint queries.
- Risks:
  - `isCLibraryFunction` combines builtin fuzzy matching with ordinary identifier matching; false positives are reduced but not impossible for inline/external functions.
  - comparison helpers only succeed when values can be resolved as `NonLoc` after a load; otherwise they quietly return false.
- Study notes: `isCLibraryFunction` is foundational because `CallDescription` relies on it for CLibrary matching.
