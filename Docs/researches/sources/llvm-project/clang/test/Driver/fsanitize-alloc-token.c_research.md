# Research: sources/llvm-project/clang/test/Driver/fsanitize-alloc-token.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-alloc-token.c`
Comprehensive driver test for the `alloc-token` sanitizer: enable/disable behavior, compatibility with `undefined/cfi/kcfi/memtag`, incompatibility with `address` and `memory`, rejection of trap/recover forms, bare-metal allowance, and extra toggles such as `-fsanitize-alloc-token-fast-abi`, `-fsanitize-alloc-token-extended`, `-falloc-token-max`, and `-Xclang -falloc-token-mode=...`. This file sits at the boundary of sanitizer policy, ABI mode selection, and frontend-only expert knobs.
