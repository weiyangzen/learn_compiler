# Research: sources/llvm-project/clang/include/clang/Basic/CFProtectionOptions.def

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/CFProtectionOptions.def`
Tiny macro list defining control-flow branch label schemes: `Unlabeled` and `FuncSig`. It is intentionally include-driven and only expands when `CF_BRANCH_LABEL_SCHEME` is defined, then undefines the macro. The integration role is to keep enum members and flag-string mappings synchronized across consumers. Risk is low, but adding a new scheme requires every consumer macro expansion path to remain exhaustive.
