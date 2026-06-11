# Research: sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx2a.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx2a.cpp`
Exercises C++20 constant initialization with constexpr destructors and static/thread-local locals that should not need guards or global init functions. Key objects are `a`, `b`, `c`, `d`, `d_arr`, `d_tl`, and locals in `f`/`g`; the main risk is regressing to dynamic init or emitting atexit/guard scaffolding when constant init is now permitted.
