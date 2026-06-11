# Research: sources/llvm-project/clang/test/CodeGenCXX/vararg-conversion-ctor.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-conversion-ctor.cpp`
This test ensures a variadic conversion constructor remains called through a variadic IR signature. Global objects `a`, `b`, and array elements of `c` in `main()` all funnel through `A::A(...)`, and checks look for `call void (ptr, ...)`. Risk is accidentally lowering constructor calls as fixed-arity.
