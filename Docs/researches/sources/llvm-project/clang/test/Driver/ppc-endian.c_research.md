# Research: sources/llvm-project/clang/test/Driver/ppc-endian.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-endian.c`
Simple triple-rewrite test for PowerPC endianness flags. It shows `-mbig-endian` and `-mlittle-endian` can flip `powerpc`/`powerpcle` and `powerpc64`/`powerpc64le` triples at cc1 invocation time; integration role is early target normalization. Study note: this file is narrow but important because endian selection is modeled as triple mutation, not only target features.
