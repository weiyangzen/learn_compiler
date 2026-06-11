# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_schedule_messages.cpp

Source group: `group-005936-897e184d3fe7`
Grouped report: `Docs/researches/groups/group-005936-897e184d3fe7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_schedule_messages.cpp`
- Purpose: negative coverage for the `schedule(...)` clause on `target parallel for simd`.
- Important symbols/config: template `tmain<T,S,N,ST>` plus `main`; accepted schedule keywords are explicitly baked into expected messages: `static`, `dynamic`, `guided`, `auto`, `runtime`, `monotonic`, `nonmonotonic`, `simd`.
- Dependencies: clause parser, chunk-size semantic checks, duplicate `schedule` rejection, type/value lookup, and OpenMP loop-shape checking.
- Integration role: verifies both syntactic recovery and semantic enforcement for malformed schedules, invalid chunk expressions, non-integral values, negative/zero chunks, and misuse of dependent names or type names as chunk arguments.
- Risks/study notes: the expected token list in diagnostics is a strong contract for parser UX; if clause spelling support changes, this file will fail loudly and should be updated with care.
