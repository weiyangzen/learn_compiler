# Research: sources/llvm-project/clang/test/Driver/sycl-windows.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sycl-windows.cpp`
Purpose: Windows/MSVC-specific SYCL runtime-linking test for dependent libraries, CRT compatibility, debug vs release runtime names, linker library paths, and `-nolibsycl`. Important symbols/configs are `--dependent-lib=LLVMSYCL{,d}`, `/MD` vs `/MT`, `-fms-runtime-lib=*`, `-libpath:...`, `-defaultlib:LLVMSYCL`, and `/IGNORE:4078`; integration role is blending SYCL runtime policy with MSVC CRT rules. Risk: subtle because part of the linkage is compiler-embedded and part is linker-stage, and both `clang` and `clang_cl` are covered.
