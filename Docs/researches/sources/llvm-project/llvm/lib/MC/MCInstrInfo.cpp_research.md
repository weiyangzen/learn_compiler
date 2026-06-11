# Research: sources/llvm-project/llvm/lib/MC/MCInstrInfo.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCInstrInfo.cpp`
This file supplies deprecated-instruction reporting via `MCInstrInfo::getDeprecatedInfo()`. It first consults per-opcode complex callbacks, then falls back to feature-bit indexed `DeprecatedFeatures` and emits a generic `"deprecated"` string. Integration is small but user-visible in diagnostics; the obvious limitation is the intentionally vague message and strict dependence on target-populated deprecation tables.
