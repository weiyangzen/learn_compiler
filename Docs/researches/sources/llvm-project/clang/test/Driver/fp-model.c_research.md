# Research: sources/llvm-project/clang/test/Driver/fp-model.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fp-model.c`
Broader floating-point mode test around `-ffp-model={aggressive,fast,precise,strict}` and related flags such as `-ffp-contract`, `-frounding-math`, `-ftrapping-math`, `-Ofast`, and complex-range settings. It checks both override warnings and the exact bundle of cc1 flags implied by each model; this is central to driver semantic composition, with risk concentrated in partial overrides and exception-behavior defaults.
