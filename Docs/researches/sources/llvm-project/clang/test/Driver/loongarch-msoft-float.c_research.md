# Research: sources/llvm-project/clang/test/Driver/loongarch-msoft-float.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-msoft-float.c`
Purpose: validates `-msoft-float` as `-f`, `-d`, `-lsx`, ABI `lp64s`, and warns away conflicting `-mfpu=64` / `-mabi=lp64d`. Important checks span `CC1`, `WARN`, and `IR`. Integration role: establishes the soft-float preset across driver and IR layers. Risk: this couples ABI, FPU, and SIMD defaults, so policy changes would touch several expectations.
