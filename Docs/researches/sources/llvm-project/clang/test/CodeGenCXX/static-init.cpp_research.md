# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init.cpp`
Large mixed regression suite for static and thread-safe initialization, inline functions with statics, local statics in constructors/destructors and local classes, and a C++20 path where a `static const` object with constexpr destructor can be emitted as a constant. The main dependencies are `__cxa_guard_*`, `__cxa_atexit`, versioned checks (`CHECK98`, `CHECK11`, `CHECK20`), and many mangled guard/global names. Study this file when touching local-static emission because it covers linkage, COMDAT, guard sharing across ctor/dtor variants, and constant-vs-dynamic initialization boundaries.
