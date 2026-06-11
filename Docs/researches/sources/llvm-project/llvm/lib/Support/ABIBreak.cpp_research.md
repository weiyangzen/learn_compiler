# Research: sources/llvm-project/llvm/lib/Support/ABIBreak.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/Support/ABIBreak.cpp`
- Purpose: defines a single link-visible sentinel variable selected by `LLVM_ENABLE_ABI_BREAKING_CHECKS`.
- Important symbols: `llvm::EnableABIBreakingChecks` or `llvm::DisableABIBreakingChecks`.
- Dependencies: compile-time configuration from `llvm/Config/abi-breaking.h`.
- Integration role: causes link/load failures when an API client and LLVM library disagree on ABI-breaking-check configuration.
- Risks: code is excluded under `_MSC_VER`, so this enforcement mechanism is non-uniform across toolchains.
- Study notes: the file is intentionally tiny because the ABI check works through symbol presence, not runtime logic.
