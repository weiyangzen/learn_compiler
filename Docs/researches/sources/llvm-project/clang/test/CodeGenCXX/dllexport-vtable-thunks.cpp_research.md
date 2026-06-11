# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-vtable-thunks.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-vtable-thunks.cpp`
Purpose: checks that vtable-adjusting thunks created for exported classes are themselves emitted with export attributes on Windows GNU/Itanium and PS targets. It covers both multiple inheritance (`C : A, B`) and virtual inheritance (`Derived : virtual Base`).

Important symbols are thunk entry points `_ZThn8_N1C1mEv` and `_ZTv0_n24_N7Derived1mEv`. Dependencies are ABI thunk generation and target-specific `DSO_ATTRS` substitution in `FileCheck`. Integration role: protects export decoration on synthesized virtual-dispatch helpers, not just on primary methods. Risk/study note: failures here usually reflect thunk linkage/visibility bugs rather than class semantic issues.
