# Research: sources/llvm-project/clang/include/clang/InstallAPI/DylibVerifier.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/DylibVerifier.h`
- Purpose: compares AST-derived API records against symbols/attributes extracted from a Mach-O dylib or interface file.
- Important symbols/configuration: `VerificationMode`, `LibAttrs`, `ZipperedDeclSource`, main class `DylibVerifier` with `verify()` overloads, `verifyRemainingSymbols()`, `verifyBinaryAttrs()`, `setTarget()`, and internal `VerifierContext` tracking target slice, state, and diagnostics.
- Dependencies/integration/risk/study notes: heavy integration point between frontend-collected records and LLVM Mach-O/TextAPI model types. Risk is high: availability, visibility, reexports, zippered binaries, aliases, demangling, and DWARF-backed source locations all affect correctness.
