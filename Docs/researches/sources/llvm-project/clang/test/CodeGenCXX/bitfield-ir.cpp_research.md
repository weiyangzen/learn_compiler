# Research: sources/llvm-project/clang/test/CodeGenCXX/bitfield-ir.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-ir.cpp`
IR-level optimization test showing how incrementing bitfields is lowered depending on layout. `Tail` and `Char` allow narrow loads/stores (`i16`/`i8`) while `Int` uses masked `i32` read-modify-write sequences because a full storage unit is shared with a following `int`. This file ties record layout to concrete optimized IR patterns; study note is that destructor presence in `Tail` affects layout policy but not these specific access sequences.
