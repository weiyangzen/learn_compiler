# Research: sources/llvm-project/clang/test/Driver/riscv-toolchain-gcc-multilib-reuse.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-toolchain-gcc-multilib-reuse.c`
- Purpose: tests multilib directory reuse/compatibility heuristics against a GCC RISC-V ELF SDK.
- Important configuration: `--print-multi-directory` is checked for exact reuse outcomes across varying `-march`/`-mabi`, including cases where extensions like `zfh` or vector crypto still reuse a simpler multilib.
- Dependencies: multilib input tree, `FileCheck`.
- Integration role: codifies how Clang chooses the “closest compatible” GCC multilib rather than demanding exact ISA-string matches.
- Risks: subtle compatibility policy; changes can silently affect link success or library selection.
- Study note: the distinction between exact-match and reuse behavior is the whole point of this file.
