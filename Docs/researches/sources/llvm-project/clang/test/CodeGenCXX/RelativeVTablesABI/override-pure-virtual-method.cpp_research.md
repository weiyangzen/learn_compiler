# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/override-pure-virtual-method.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/override-pure-virtual-method.cpp`
Purpose: checks relative-vtable encoding for pure virtual slots and derived overrides. `A`’s pure `foo` slot should be literal zero rather than referencing `__cxa_pure_virtual`, while `B`’s vtable should point to concrete overrides for both `foo` and `bar`. Integration role is preserving the pure-slot convention inside relative tables; risk is accidentally materializing runtime pure-virtual stubs or mis-encoding null relative entries.
