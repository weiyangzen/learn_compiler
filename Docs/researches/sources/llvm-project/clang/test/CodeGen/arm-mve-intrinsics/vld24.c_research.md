# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vld24.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vld24.c`
Purpose: validates interleaved load/store intrinsics returning or consuming tuple structs (`x2`, `x4`) for MVE vectors, despite the filename bundling both `vld*` and `vst*` cases. Important symbols are tuple types like `float16x8x2_t`, `uint8x16x4_t`, `uint32x4x2_t`, `vld2q_*`, `vld4q_*`, `vst2q_*`, `vst4q_*`, and the explicit `extractvalue`/`insertvalue` sequences used to marshal aggregate returns and arguments. Dependencies are `arm_mve.h`, tuple ABI layout, and LLVM intrinsics `llvm.arm.mve.vld2q.*`, `vld4q.*`, `vst2q.*`, `vst4q.*`; the `RUN` pipeline adds `sroa` and `early-cse` because aggregate shaping matters here. Integration role: this is ABI-sensitive coverage, checking how Clang represents MVE tuple structs in IR and how field access like `.val[0]` optimizes. Risks: these tests are brittle against aggregate ABI or IR canonicalization changes; they also rely on exact structural coercions, not just opcode presence. Study note: `load_into_variable` and `extract_one_vector` are the best minimal examples of how tuple-returning intrinsics flow through user code.
