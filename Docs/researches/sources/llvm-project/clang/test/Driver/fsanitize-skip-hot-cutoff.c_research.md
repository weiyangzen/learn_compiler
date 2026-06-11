# Research: sources/llvm-project/clang/test/Driver/fsanitize-skip-hot-cutoff.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-skip-hot-cutoff.c`
Tests parsing and expansion of `-fsanitize-skip-hot-cutoff=` mappings from sanitizer groups to float cutoffs, including pseudo-group `undefined`, subset overrides, omission for `0.0`, and many invalid forms. It is a pure driver argument parser/composer for profile-guided sanitizer suppression.
