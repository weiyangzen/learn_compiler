# Research: sources/llvm-project/clang/test/Analysis/_Bool-increment-decrement.c

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/_Bool-increment-decrement.c`
Behavioral test for `_Bool` normalization under increment/decrement. It uses `clang_analyzer_eval` to confirm assignments from nonzero values become `1`, `b++` saturates to `1`, and decrement flips between `0` and `1` per C boolean conversion rules. Study note: this file is about symbolic value semantics, not parser correctness.
