# Research: sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor.cpp`
Tests ordinary delegating constructors plus two ABI-heavy cases: defaulted zeroing behavior and virtual-base/VTT constructor setup for `Derived`. Important symbols are the zero-store for `DelegatingWithZeroing` and the explicit vptr/VTT/address-point logic; risks include FIXME’d zero-init handling and sensitivity to constructor ordering between CIR and OGCG.
