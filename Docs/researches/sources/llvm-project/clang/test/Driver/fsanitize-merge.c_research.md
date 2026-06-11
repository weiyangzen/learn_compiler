# Research: sources/llvm-project/clang/test/Driver/fsanitize-merge.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-merge.c`
Parallel to the annotate-debug-info test, but for `-fsanitize-merge` and `-fno-sanitize-merge`, again with pseudo-group `undefined` expansion and subset masking. Its role is to guarantee stable merge-set computation in UBSan trap-mode instrumentation.
