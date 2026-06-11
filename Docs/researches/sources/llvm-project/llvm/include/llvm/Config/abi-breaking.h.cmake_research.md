# Research: sources/llvm-project/llvm/include/llvm/Config/abi-breaking.h.cmake

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/abi-breaking.h.cmake`
Purpose: generated ABI-compatibility gate for LLVM public headers.

Key symbols/config: `LLVM_ENABLE_ABI_BREAKING_CHECKS`, `LLVM_ENABLE_REVERSE_ITERATION`, export macro selection via `ABI_BREAKING_EXPORT_ABI`, and link-time mismatch enforcement using either MSVC `#pragma detect_mismatch` or weak-symbol probes (`EnableABIBreakingChecks` / `DisableABIBreakingChecks`). Dependencies/integration: includes `llvm-config.h`; shared-library export rules vary by platform and `LLVM_ENABLE_LLVM_EXPORT_ANNOTATIONS`. Risks/study notes: this file directly affects C++ ABI and link compatibility; disabling enforcement via `LLVM_DISABLE_ABI_BREAKING_CHECKS_ENFORCING` is a deliberate escape hatch for header-only ADT use.
