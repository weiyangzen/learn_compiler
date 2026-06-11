# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-dynamic-cast.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-dynamic-cast.cpp`
Comprehensive MSVC dynamic-cast lowering test covering pointer, reference, and `void*` casts from direct and virtual bases, null fast-paths, vbtable offset computation, and calls to `__RTDynamicCast`/`__RTCastToVoid`. `test0`-`test9` plus `PR25606::f` verify both correct adjusted source pointers and EH cleanup behavior around casts in the presence of destructible locals; risk is wrong offset math for virtual bases or missed null/reference semantics.
