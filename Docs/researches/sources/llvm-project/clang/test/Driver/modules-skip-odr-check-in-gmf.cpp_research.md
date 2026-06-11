# Research: sources/llvm-project/clang/test/Driver/modules-skip-odr-check-in-gmf.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-skip-odr-check-in-gmf.cpp`
- Purpose: verifies default enabling of `-fskip-odr-check-in-gmf` and how the negative spelling behaves.
- Important configuration: plain `-std=c++20` emits the flag; driver-level `-fno-skip-odr-check-in-gmf` is unused; only `-Xclang -fno-skip-odr-check-in-gmf` reaches cc1 and overrides.
- Dependencies/integration: documents a frontend-only knob with limited driver support.
- Risks/study notes: useful example of a flag accepted only through `-Xclang`.
