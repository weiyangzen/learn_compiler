# Research: sources/llvm-project/clang/test/Analysis/bitwise-shift-sanity-checks.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-sanity-checks.c`
Purpose: sanity/non-crash suite for BitwiseShift, plus documentation examples and one explicit engine limitation around signed arithmetic overflow. Key symbols/config: `shift_unsigned`, `signed_arithmetic_good/bad`, `large_left`, `large_right`, casts from double, `strange_cast`. Integration role: ensures the checker stays quiet on clearly safe code and survives unusual operand widths. Risk/study note: two functions intentionally show current misclassification caused by core engine overflow reasoning.
