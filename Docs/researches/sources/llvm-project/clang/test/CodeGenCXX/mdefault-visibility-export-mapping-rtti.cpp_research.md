# Research: sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping-rtti.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping-rtti.cpp`
Large AIX RTTI/visibility matrix test using `typeid`, virtual classes `s`/`t`, incomplete types `C`/`D`, and compiler-emitted fundamental RTTI objects, under multiple export-mapping and `-fvisibility=hidden` combinations. It establishes which RTTI/vtable/name symbols are `internal`, plain, `hidden`, or `dllexport`, and how `type_visibility("default")` and the `FUNDAMENTAL_IS_EXPLICIT` macro alter that; main risk is inconsistent visibility propagation across incomplete types, explicit type visibility, and compiler-synthesized fundamental RTTI.
