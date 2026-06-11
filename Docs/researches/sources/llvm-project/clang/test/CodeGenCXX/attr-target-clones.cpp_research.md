# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones.cpp`
- Purpose: lightweight x86 `target_clones` smoke test for overloaded free functions and class template members/specializations.
- Important symbols/config: `overloaded(int)` and `overloaded(const char*)` both use clone sets; template `C<T,U>::foo()` is cloned in the primary template, an `int` partial specialization, and a `double,float` explicit specialization, while `C<float,U>::foo()` is plain.
- Dependencies/integration: focuses on call-site behavior (`use_overloaded`, `uses_specialized`) rather than full resolver internals, complementing the more detailed MV tests.
- Risks: minimal check surface means dispatch bugs could slip through if function bodies still exist but resolution is wrong. Study note: explicit specializations may independently opt in/out of target cloning.
