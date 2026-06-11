# Research: sources/llvm-project/clang/test/Driver/zos-comp-cxx.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/zos-comp-cxx.cpp`
z/OS C++ compile-driver test for default macros, libc++ include roots, resource-dir wrappers, system include override via `-mzos-sys-include`, and interactions with `-nostdinc`, `-nostdinc++`, `-nostdlibinc`, `-nobuiltininc`, plus user `_XOPEN_SOURCE`. Important because include-path layering and default macros are very platform-specific.
