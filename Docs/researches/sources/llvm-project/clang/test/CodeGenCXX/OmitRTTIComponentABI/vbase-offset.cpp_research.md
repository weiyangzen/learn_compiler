# Research: sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/vbase-offset.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/vbase-offset.cpp`
Virtual-thunk regression for the omit-RTTI vtable ABI, checking that the thunk subtracts two components instead of three when loading vbase offsets. `Base`/`Derived` and their `f(int)` methods are the probes; integration role is thunk arithmetic against changed vtable layout.
