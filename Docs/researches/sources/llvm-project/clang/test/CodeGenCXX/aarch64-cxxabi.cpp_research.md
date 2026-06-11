# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-cxxabi.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-cxxabi.cpp`
Purpose: multi-topic regression test for AArch64-specific C++ ABI choices versus generic Itanium/AArch32. Covered points include key-function timing, 64-bit guard variables using only the low bit, member-function-pointer virtual discrimination via shifted `adj`, `va_list` mangling as `St9__va_list`, constructors not returning `this`, and use of `__cxa_atexit`. It integrates name mangling, object model, static initialization, and call ABI; this is a high-value study file because each subsection maps to a distinct ABI rule.
