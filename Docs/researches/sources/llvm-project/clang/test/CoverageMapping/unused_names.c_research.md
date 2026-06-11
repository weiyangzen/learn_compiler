# Research: sources/llvm-project/clang/test/CoverageMapping/unused_names.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/unused_names.c`
Purpose: checks profile name emission for used vs uninstantiated/unused functions, including a system-header inline. Key symbols are `foo`, `bar`, `baz`, `qux`, self-include via `IS_SYSHEADER`, and `@__llvm_prf_nm`; integration is profile-data symbol generation rather than dumped mapping. Risk/study: useful if name-section bloat or system-header instrumentation regressions appear.
