# Research: sources/llvm-project/clang/test/Driver/prefixed-tools.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/prefixed-tools.c`
Tests `-B` lookup of target-prefixed assembler and linker binaries. It shows the driver resolves `x86_64--linux-as` and `x86_64--linux-ld` for both default and `-m32` cases; integration role is toolchain discovery rather than target semantics. Study note: it confirms that multilib mode does not change the prefix basename in this setup.
