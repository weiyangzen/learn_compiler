# Research: sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/simple-vtable-definition.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/simple-vtable-definition.cpp`
Tests `-fexperimental-omit-vtable-rtti` under `-fno-rtti`, expecting vtables to contain only offset-to-top plus function entry, both for pointer and relative-vtable modes. Integration role is alternate vtable layout generation, with explicit checks that RTTI helper symbols are absent.
