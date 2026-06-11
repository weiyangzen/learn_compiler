# Research: sources/llvm-project/clang/test/Driver/fsanitize-stable-abi.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-stable-abi.c`
Checks `-fsanitize-stable-abi` as an ASan-only modifier on Apple arm64. Without ASan it is warned as unused; with ASan it injects LLVM options disabling inlining-sensitive ASan behavior (`-asan-instrumentation-with-call-threshold=0`, `-asan-max-inline-poisoning-size=0`), which makes it ABI/tooling sensitive.
