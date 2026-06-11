# Research: sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-divergence.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-divergence.c`
Purpose: demonstrates that enabling and then “fully skipping” UBSan checks does not perfectly restore unsanitized optimized IR, specifically losing `nsw` on integer add. Important symbols/config: `overflow`, `-fsanitize=signed-integer-overflow`, `-fsanitize-skip-hot-cutoff`, `-fallow-runtime-check-skip-hot-cutoff`, and `CLEAN-O1` vs `UBSAN-O1`; integration is interaction between sanitizer insertion and later optimization. Risks/study notes: valuable as a behavioral warning test, not a correctness check for exact equivalence.
