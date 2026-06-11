# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/typeid.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/typeid.cpp`
Purpose: mixed static and dynamic `typeid` lowering test, including global `type_info` references, dynamic type extraction via vtable, null-check-and-throw behavior, and use inside a `try`/`catch`. Important symbols are globals like `int_ti`, `A_ti`, `a_ti`, the before/after shift from `cir.vtable.get_type_info` to explicit vptr bitcast plus `ptr_stride -1`, and function `f(void*)` calling `typeid(*static_cast<A*>(arg)).name()` under EH; dependencies are RTTI object layout, vtable layout, `__gxx_personality_v0`, and `__cxa_bad_typeid`. Integration role: this is the deeper RTTI lowering test for CIR’s ABI-lowering pass; risk/study note: the key ABI detail is that type_info lives at a negative slot relative to the vptr.
