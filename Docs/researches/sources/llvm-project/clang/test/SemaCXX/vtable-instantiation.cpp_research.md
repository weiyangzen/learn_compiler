# Research: sources/llvm-project/clang/test/SemaCXX/vtable-instantiation.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vtable-instantiation.cpp`
Purpose: regression tests that template vtables and singleton-like static instances trigger instantiation of virtual member bodies, surfacing errors in those bodies. Important symbols are `PR8640::C1/C2`, `PR9325::Target/Provider`, and `PR10020::GMG`; integration role is linkage/instantiation timing for polymorphic templates. Study note: failures are intentionally indirect, proving Sema instantiates virtual members when vtables/objects are needed.
