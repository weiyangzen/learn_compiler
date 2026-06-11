# Research: sources/llvm-project/clang/include/clang/Rewrite/Frontend/FixItRewriter.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/FixItRewriter.h`
- Purpose: diagnostic consumer adapter that applies fix-it hints into rewritten files while forwarding diagnostics.
- Important symbols: `FixItOptions` policy knobs (`InPlace`, `FixWhatYouCan`, `FixOnlyWarnings`, `Silent`) and `FixItRewriter` methods `HandleDiagnostic`, `WriteFixedFile(s)`, `Diag`, `IsModified`.
- Dependencies/integration/risk: combines `DiagnosticsEngine`, `edit::EditedSource`, and `Rewriter`; behavior depends on diagnostics stream ordering and fix-it applicability, with `NumFailures`/`PrevDiagSilenced` tracking partial-failure and filtering state.
