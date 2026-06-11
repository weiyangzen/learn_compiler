# Research: sources/llvm-project/clang/test/Driver/unsupported-target-vendor.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unsupported-target-vendor.c`
Exercises the special `firmware` OS handling: Apple vendor is allowed without crashing, non-Apple vendors must fail with a specific LLVM error. This is notable because it tests a low-level target parsing/assertion path rather than regular driver diagnostics.
