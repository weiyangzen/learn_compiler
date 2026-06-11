# Research: sources/llvm-project/clang/test/Driver/virtual-function-elimination.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/virtual-function-elimination.cpp`
Checks gating of `-fvirtual-function-elimination`: it requires full LTO and auto-enables `-fwhole-program-vtables`, while explicitly disabling whole-program vtables is rejected. This is important ThinLTO/full-LTO policy coverage for devirtualization-related ABI optimization.
