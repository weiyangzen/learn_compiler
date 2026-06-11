# Research: sources/llvm-project/clang/test/Driver/undefined-libs.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/undefined-libs.cpp`
Negative test for option value validation of `-stdlib=`, `-rtlib=`, and `-unwindlib=`. It verifies one clear diagnostic per bad value and no extra noise, so it guards driver-side enum parsing rather than backend behavior. Integration role is CLI UX stability for library-selection flags.
