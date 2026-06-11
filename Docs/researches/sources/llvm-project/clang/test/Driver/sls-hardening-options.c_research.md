# Research: sources/llvm-project/clang/test/Driver/sls-hardening-options.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sls-hardening-options.c`
Purpose: validates parsing and target gating of `-mharden-sls=` on AArch64 and Arm. Important configs are `none`, `retbr`, `blr`, `all`, `nocomdat`, duplicates, invalid mixtures, and unsupported Arm sub-architectures; emitted target features are `+harden-sls-retbr`, `+harden-sls-blr`, and `+harden-sls-nocomdat`. Integration role: ensures multi-value option parsing maps cleanly to backend features and diagnoses unsupported CPUs correctly; risk is combinatorial parser behavior and target-capability drift.
