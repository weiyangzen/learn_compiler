# Research: sources/llvm-project/clang/test/Driver/systemz-features.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/systemz-features.cpp`
Purpose: tests SystemZ feature toggles `-mhtm`/`-mno-htm` and `-mvx`/`-mno-vx`. Important emitted target features are `+/-transactional-execution` and `+/-vector`, with last-option-wins ordering checked. Risk: small but directly tied to backend feature wiring.
