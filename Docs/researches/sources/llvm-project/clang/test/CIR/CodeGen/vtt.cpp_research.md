# Research: sources/llvm-project/clang/test/CIR/CodeGen/vtt.cpp

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vtt.cpp`
Purpose: ABI/codegen regression for virtual inheritance, VTTs, construction vtables, RTTI, and constructor lowering for `D : B, C` with shared virtual base `A`.

Important symbols/configuration: dual pipelines are checked with and without RTTI via `-fno-rtti`; key symbols are `_ZTV1D`, `_ZTT1D`, `_ZTC1D0_1B`, `_ZTC1D16_1C`, `_ZTI1D`, plus C1/C2 ctors `_ZN1DC1Ev`, `_ZN1DC2Ev`, `_ZN1BC2Ev`, `_ZN1CC2Ev`, `_ZN1AC2Ev`. CIR-specific ops under test include `cir.vtt.address_point`, `cir.vtable.get_vptr`, `cir.base_class_addr`, and record metadata like `!rec_D`.

Dependencies/integration role: depends on Itanium C++ ABI layout rules and compares CIR output against both CIR-lowered LLVM IR and Clang’s original LLVM codegen (`OGCG`). It anchors CIR’s class-layout and ctor/VTT lowering against established ABI behavior.

Risks/study notes: highly layout-sensitive; offsets like `16`, `24`, `40`, and `-24/-40` are the test’s core invariants. The note says VTT implicit-argument handling coverage is still incomplete, so this is strong on emitted layout and ctor sequencing, not exhaustive semantic coverage.
