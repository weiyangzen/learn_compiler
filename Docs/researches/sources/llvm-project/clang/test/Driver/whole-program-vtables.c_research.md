# Research: sources/llvm-project/clang/test/Driver/whole-program-vtables.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/whole-program-vtables.c`
Validates that `-fwhole-program-vtables` requires `-flto`, is removable via `-fno-whole-program-vtables`, and is not implied by `-funified-lto`. Integration role is driver gating for a whole-program optimization with LTO dependence.
