# Research: sources/llvm-project/clang/test/Driver/split-lto-unit.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/split-lto-unit.c`
Purpose: verifies when `-fsplit-lto-unit` is auto-enabled, explicitly enabled/disabled, or rejected with CFI/whole-program-vtables combinations across Linux, Darwin, PS4, and PS5. Important configs are `-flto=thin|full`, `-funified-lto`, `-fwhole-program-vtables`, and `-fsanitize=cfi`; integration role is coordinating LTO partitioning policy with whole-program analyses. Risk: target- and mode-specific defaults are subtle, so this guards non-obvious driver policy.
