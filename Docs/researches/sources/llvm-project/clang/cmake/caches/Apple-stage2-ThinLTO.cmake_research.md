# Research: sources/llvm-project/clang/cmake/caches/Apple-stage2-ThinLTO.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Apple-stage2-ThinLTO.cmake`
Very small variant enabling `LLVM_ENABLE_LTO THIN` before including `Apple-stage2.cmake`. Its only role is selecting a ThinLTO-flavored Apple stage2. No internal logic beyond composition.
