# Research: sources/llvm-project/clang/test/Preprocessor/zos-target.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Preprocessor/zos-target.c`
Purpose: validates z/OS target-level parsing for `-mzos-target=*` and whether `__TARGET_LIB__` is defined. Important cases cover `current`, named levels like `zosv2r5`, raw hex forms, discontinued-level diagnostics, and invalid-argument diagnostics. Dependencies/integration: gated by `REQUIRES: target={{s390x-ibm-zos}}`; exercises driver/frontend option parsing rather than C semantics. Risk/study note: the exact diagnostic text is part of the test surface, so wording changes will break it.
