# Research: sources/llvm-project/clang/test/Driver/aarch64-security-options.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-security-options.c`
Purpose: exercises generic AArch64 return-address signing and branch-protection driver lowering, including `-msign-return-address`, `-mbranch-protection=standard`, conflict precedence, and diagnostics for bad values. Important emitted flags are `-msign-return-address=*`, key selection, `-mbranch-target-enforce`, and `-mguarded-control-stack`. Risk/study: high-signal policy file for non-PAuthABI security options.
