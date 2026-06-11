# Research: sources/llvm-project/clang/test/Driver/riscv64-toolchain-extra.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv64-toolchain-extra.c`
- Purpose: riscv64 counterpart to the no-GCC fallback-discovery test.
- Important configuration: symlinked driver-relative discovery of linker, headers, sysroot libs, and compiler-rt CRT/builtins for `riscv64-unknown-elf`.
- Dependencies: POSIX symlink support, temporary directory setup, `FileCheck`.
- Integration role: covers the same fallback search path as the riscv32 extra test, but for LP64 bare-metal.
- Risks: same filesystem sensitivity as the riscv32 variant.
- Study note: confirms the fallback logic is width-agnostic except for target-specific paths/artifacts.
