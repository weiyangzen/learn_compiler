# Research: sources/llvm-project/clang/test/Driver/baremetal-undefined-symbols.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-undefined-symbols.c`
- Purpose: checks linker argument ordering around `-T`, `-u`, and `--defsym`.
- Key coverage: across AArch64, Arm, and RISC-V bare-metal triples, `-T a.lds` and `-u foo` must precede `--defsym=FOO=10`.
- Dependencies/integration: `%clang -###`, `--gcc-toolchain=`, `-Xlinker`, `FileCheck`.
- Risks/study notes: narrow but ABI-relevant because some linkers are sensitive to script and undefined-symbol ordering.
