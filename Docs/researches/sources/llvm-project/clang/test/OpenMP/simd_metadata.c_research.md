# Research: sources/llvm-project/clang/test/OpenMP/simd_metadata.c

Source group: `group-005913-2f4f37691b56`
Grouped report: `Docs/researches/groups/group-005913-2f4f37691b56_research.md`

## `sources/llvm-project/clang/test/OpenMP/simd_metadata.c`
- Purpose: IR metadata test for OpenMP SIMD vectorization hints, access-group emission, and alignment assumptions across target triples and ISA feature levels.
- Important symbols/configuration: functions `h1`, `h2`, `h3`; `RUN:` lines vary x86/i386/powerpc plus `+avx`/`+avx512f`; `CHECK` prefixes assert `llvm.assume` alignment bundles, `llvm.loop.vectorize.width`, `llvm.loop.parallel_accesses`, and deliberate suppression of `!llvm.access.group` when `safelen` is present.
- Dependencies: depends on Clang C/OpenMP codegen, target-dependent default SIMD alignment selection, and LLVM loop/access metadata conventions.
- Integration role: verifies the ABI-relevant contract between front-end OpenMP clauses and backend vectorization metadata, especially how `aligned`, `simdlen`, and `safelen` affect emitted IR.
- Risks/study notes: target-specific expected alignment values make this sensitive to backend policy changes; the key distinction is that `safelen` disables parallel-access metadata even when vector-width metadata is still present.
