# Research: sources/llvm-project/clang/test/Driver/fprofile-continuous.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fprofile-continuous.c`
Tests `-fprofile-continuous` under profile-generation modes, especially whether runtime counter relocation (`-mllvm -runtime-counter-relocation`) is added for specific platforms. It also validates that the option is rejected unless paired with `-fprofile-generate`, `-fprofile-instr-generate`, or `-fcs-profile-generate`; integration role is profiling-runtime policy selection.
