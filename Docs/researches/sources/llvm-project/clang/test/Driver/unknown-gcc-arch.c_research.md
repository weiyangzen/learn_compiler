# Research: sources/llvm-project/clang/test/Driver/unknown-gcc-arch.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unknown-gcc-arch.c`
Ensures external assembler invocation gets the correct architecture mode flags when target triple and `-m32`/`-m64` overrides disagree. It checks x86, PowerPC, and SPARC mappings such as `--32`, `--64`, `-a32`, `-a64`, `-32`, `-64`. Integration role is driver-to-assembler ABI correctness.
