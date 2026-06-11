# Research: sources/llvm-project/clang/test/Driver/loongarch-mfpu.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mfpu.c`
Purpose: covers direct `-mfpu=` mapping for LoongArch across `64`, `32`, `0`, and `none`, both at cc1 option level and in LLVM IR attributes. Important symbols are `CC1-FPU64/32/0` and `IR-FPU64/32/0`, which encode the expected feature/ABI matrix: `64 -> +f +d lp64d`, `32 -> +f -d lp64f`, `none/0 -> -f -d lp64s`. Integration role: defines the driver’s source of truth for FPU-to-ABI coupling. Study note: `0` and `none` are tested as exact aliases.
