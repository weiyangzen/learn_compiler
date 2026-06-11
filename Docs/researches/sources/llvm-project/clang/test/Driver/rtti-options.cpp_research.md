# Research: sources/llvm-project/clang/test/Driver/rtti-options.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/rtti-options.cpp`
Purpose: regression test for driver handling of RTTI, C++ exceptions, and `-fsanitize=vptr` across generic Linux vs PS4/PS5. Key checks are last-option-wins for `-frtti`/`-fno-rtti`, C-mode `-fcxx-exceptions` being unused, Linux hard errors for `vptr` with `-fno-rtti`, and PS4/PS5 warning-only implicit disable; it depends on `%clang -###` and `FileCheck`, and protects target-specific sanitizer/RTTI policy wiring. Risk: these checks are order- and wording-sensitive, so small diagnostic or default-policy changes can break the test.
