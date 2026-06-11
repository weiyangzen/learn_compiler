# Research: sources/llvm-project/clang/test/Driver/mips-cpu64abi32.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-cpu64abi32.c`
Purpose: focused test that 64-bit MIPS CPUs can still pair with O32 ABI, both by default under some `-march=` choices and explicitly with `-mabi=32`. Integration role: documents mixed-width CPU/ABI legality and normalization. Study note: the file is intentionally narrow compared with `mips-abi.c`.
