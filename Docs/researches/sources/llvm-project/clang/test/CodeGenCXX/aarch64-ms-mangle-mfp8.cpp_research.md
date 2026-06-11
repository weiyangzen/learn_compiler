# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-ms-mangle-mfp8.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-ms-mangle-mfp8.cpp`
Purpose: checks MSVC mangling for scalar `__mfp8` and NEON vector wrappers of `__mfp8` on AArch64 Windows. The overload set ensures distinct encodings for scalar, 8-lane, and 16-lane vector forms. Risk is incorrect treatment of `__mfp8` as an ordinary integer/float type in Microsoft mangling.
