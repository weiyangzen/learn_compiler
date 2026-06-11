# Research: sources/llvm-project/clang/test/CodeGen/Mips/musttail-pic.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/musttail-pic.c`
Purpose: checks MIPS `musttail` legality in PIC mode with semantic interposition concerns; key symbols are `external_defined`, `static_func`, `hidden_defined`, callers `call_external/call_static/call_hidden`, and the `-pic-level 2 -fhalf-no-semantic-interposition` configuration; integration role is proving only DSO-local call targets remain musttail-eligible; risk/study note: the diagnostic policy is target- and relocation-model-specific, so ABI changes can invalidate it.
