# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallDescription.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallDescription.cpp`
- Purpose: implements declarative call matching used by checkers to recognize functions/methods across C/C++/ObjC-adjacent analysis paths.
- Important symbols:
  - `CallDescription::CallDescription(...)`: normalizes required arg/param counts; `RequiredParams` defaults to `RequiredArgs`.
  - `matches(const CallEvent &)`, `matchesAsWritten(const CallExpr &)`: runtime-vs-spelling matching entrypoints.
  - `matchNameOnly`, `matchQualifiedNameParts`: fast identifier-pointer comparison first, string fallback for operators/ctors/dtors, and namespace/record qualifier matching.
  - `matchesImpl(...)`: enforces `Mode` (`SimpleFunc`, `CXXMethod`, `CLibrary`, `CLibraryMaybeHardened`) and arg/param count rules.
  - `CallDescriptionSet`: compact container over multiple descriptions with `lookup`/`lookupAsWritten`.
- Dependencies: `CallEvent`, `CheckerContext::isCLibraryFunction`, `CheckerContext::isHardenedVariantOf`, Clang decl/name APIs.
- Integration role: central matcher utility for many checkers; separates “call identity” logic from checker transfer functions.
- Risks:
  - ObjC message support is explicitly absent in `matches`.
  - qualified-name matching skips unrelated contexts while walking upward, which is intentional but may surprise readers expecting strict adjacency.
  - hardened C-library mode accepts `__foo_chk` and `__builtin___foo_chk`, so checker authors need to understand count semantics.
- Study notes: the distinction between `RequiredArgs` and `RequiredParams` matters for old-style C declarations and hardened wrappers.
