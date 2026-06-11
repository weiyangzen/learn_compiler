# Research: sources/llvm-project/clang/include/clang/Basic/CFProtectionOptions.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/CFProtectionOptions.h`
Wraps `CFProtectionOptions.def` into a typed API: `CFBranchLabelSchemeKind` plus `getCFBranchLabelSchemeFlagVal`. The helper uses macro expansion for enum/string synchronization and falls back to `llvm::report_fatal_error` on unknown values, so invalid states are considered impossible. It depends only on LLVM error handling and the `.def` file, and is reused from broader option plumbing such as `CodeGenOptions`. Study note: this is a classic LLVM “X-macro” pattern for maintaining one source of truth.
