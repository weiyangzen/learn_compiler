# Research: sources/llvm-project/clang/test/Driver/fprofile-generate-temporal.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fprofile-generate-temporal.c`
Checks that `-ftemporal-profile` is only valid with `-fprofile-generate` or `-fcs-profile-generate`, and lowers to `-mllvm --pgo-temporal-instrumentation`. The file’s purpose is strict driver validation of a profiling-only knob.
