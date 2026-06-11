# Research: sources/llvm-project/clang/test/Driver/finline.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/finline.c`
Checks precedence among `-finline`, `-fno-inline`, and `-finline-functions` at `-O2`. The important behavior is that `-fno-inline` wins over function-inline requests, `-finline` suppresses separate emission of `-finline-functions`, and bare `-finline-functions` is still passed on AArch64; this guards option canonicalization more than inliner policy.
