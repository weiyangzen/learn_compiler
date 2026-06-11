# Research: sources/llvm-project/clang/test/Driver/loongarch-mlsx-error.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mlsx-error.c`
Purpose: negative test proving LSX requires a 64-bit FPU. It rejects `-mlsx` when paired with single/soft float or `-mfpu=32/0/none`. Integration role: guards architectural preconditions early in the driver. Study note: unlike LASX, LSX has only the FPU-width dependency here.
