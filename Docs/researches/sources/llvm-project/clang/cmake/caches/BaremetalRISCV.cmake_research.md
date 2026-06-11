# Research: sources/llvm-project/clang/cmake/caches/BaremetalRISCV.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/BaremetalRISCV.cmake`
Small cache for bare-metal RISC-V builtins and runtimes on `riscv64-unknown-elf` and `riscv32-unknown-elf`, forcing `Generic` system names, `MinSizeRel`, and `COMPILER_RT_BAREMETAL_BUILD`. It is focused on cross-runtime configuration rather than full distribution packaging. Study note: comments explicitly say Linux host only and macOS unsupported.
