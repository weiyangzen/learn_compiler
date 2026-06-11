# Research: sources/llvm-project/clang/test/Driver/sycl.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sycl.cpp`
Purpose: basic enable/disable test for `-fsycl`, accepted `-sycl-std=` spellings, default SYCL standard (`2020`), and ensuring `--no-offloadlib` is not misdiagnosed under `clang_cl`. Important output is presence or absence of `-fsycl-is-device` and `-sycl-std=...`; integration role is the top-level SYCL feature toggle. Risk: option alias handling and default standard policy are user-visible and easy to break.
