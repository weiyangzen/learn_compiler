# Research: sources/llvm-project/clang/test/CodeGen/PR3709-int-to-pointer-sign.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR3709-int-to-pointer-sign.c`
Purpose: regression for sign preservation when casting integer `-1` to pointer and then to `long long`; `a()` should emit `i64 -1` under x86_64, proving the intermediate pointer representation preserves the all-ones bit pattern; integration role is guarding integer/pointer cast lowering; risk/study note: this is target-width-sensitive and only checks one sentinel value.
