# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid.cpp`
This is the plain-target baseline for `typeid-with-address-space.cpp`. It checks constant RTTI globals, dynamic `typeid(a)` lowering to a runtime global, and null-deref handling in `f()` with `__gxx_personality_v0` and `__cxa_bad_typeid`. Use it to isolate semantic RTTI behavior from address-space complications.
