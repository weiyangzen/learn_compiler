# Research: sources/llvm-project/clang/unittests/Sema/ExternalSemaSourceTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/ExternalSemaSourceTest.cpp`
- Purpose: tests `ExternalSemaSource` extension points for typo correction and incomplete-type diagnosis ordering.
- Important symbols: `CompleteTypeDiagnoser`, `DiagnosticWatcher`, `NamespaceTypoProvider`, `FunctionTypoProvider`, and `ExternalSemaSourceInstaller`, which manually creates `Sema`, chains diagnostics, and installs external sources before `ParseAST`.
- Dependencies/integration: exercises semantic hooks `MaybeDiagnoseMissingCompleteType`, `CorrectTypo`, and `InitializeSema/ForgetSema` in a realistic frontend action.
- Risks/study notes: ordering is the core contract here: first successful typo provider wins; first diagnoser returning `true` short-circuits later sources; ordinary Sema tactics should run before external incomplete-type diagnosis.
