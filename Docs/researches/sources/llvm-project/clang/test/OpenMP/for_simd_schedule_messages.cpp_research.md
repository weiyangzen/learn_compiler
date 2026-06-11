# Research: sources/llvm-project/clang/test/OpenMP/for_simd_schedule_messages.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_schedule_messages.cpp`
Purpose: negative tests for `schedule(...)` on `omp for simd`.

Important symbols/configuration: template `tmain<T,S,N,ST>` and `main` cover missing/invalid kinds, malformed chunks, forbidden `runtime,3`, duplicate `schedule`, nonpositive chunk sizes, bad identifier use (`S`, `S1`), non-integral chunk expressions, and extra-token recovery. Accepted kinds explicitly include `static`, `dynamic`, `guided`, `auto`, `runtime`, `monotonic`, `nonmonotonic`, `simd`.

Dependencies/integration role: exercises parser recovery plus semantic validation of chunk expressions for the `schedule` clause in combined worksharing+simd constructs.

Risks/study notes: this is mainly grammar/semantic coverage, not runtime scheduling behavior. The diagnostic text encodes the accepted keyword set, so language changes will require synchronized updates.
