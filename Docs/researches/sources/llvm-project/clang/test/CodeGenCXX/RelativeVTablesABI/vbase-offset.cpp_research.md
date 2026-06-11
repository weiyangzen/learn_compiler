# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vbase-offset.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vbase-offset.cpp`
Purpose: checks thunk pointer adjustment for virtual bases under the relative ABI. The thunk `_ZTv0_n12_N7Derived1fEi` must load the virtual-base offset from a negative vtable slot as `i32`, then adjust `this` with that 32-bit value before tail-calling `Derived::f`. Risk is sign/width mismatch when converting classic pointer-sized offsets to relative-table `i32` slots.
