# Research: sources/llvm-project/clang/test/Driver/tsan.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/tsan.c`
Purpose: ensures `-fsanitize=thread` results in TSan IR instrumentation/runtime hooks across optimization levels and LTO modes. The probe is `__tsan_init` appearing in emitted IR for function `foo`; integration role is driver-to-pass-pipeline connectivity for TSan. Risk: presence-only, so it does not validate full instrumentation shape.
