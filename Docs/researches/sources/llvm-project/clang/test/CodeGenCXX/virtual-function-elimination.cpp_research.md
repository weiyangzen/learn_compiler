# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-function-elimination.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-elimination.cpp`
This file validates when Clang emits `llvm.type.checked.load` for hidden classes under whole-program-vtables + VFE and when it falls back to normal vtable loads. `A`, `B`, and `C` show the split for default visibility, public LTO visibility, and hidden visibility; `test_5` extends that to member-function-pointer virtual calls. Integration role is devirtualization-enabling metadata/codegen.
