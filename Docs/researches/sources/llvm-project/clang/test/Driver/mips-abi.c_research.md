# Research: sources/llvm-project/clang/test/Driver/mips-abi.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-abi.c`
Purpose: comprehensive MIPS ABI and CPU selection test covering defaults, explicit `-mabi=*`, `-march=*`, invalid ABI/CPU diagnostics, triple adjustment, and linker emulation changes. Important checks tie `-target-cpu`, `-target-abi`, rewritten triples, and linker `-m` values together. Integration role: central policy test for MIPS ABI normalization in the driver. Risk: MIPS has many interacting defaults, so this file encodes a large compatibility matrix.
