# Research: sources/llvm-project/clang/test/Index/index-kernel-invocation.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-kernel-invocation.cpp`
Minimal kernel-compilation-mode smoke test. It declares `foobar` and runs `c-index-test -index-file -arch i386 -mkernel`, checking only that the function is indexed. The dependency of interest is the compilation mode, not the source.
