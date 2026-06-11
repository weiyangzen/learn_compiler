# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_dist_schedule_messages.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_dist_schedule_messages.cpp`
Purpose: parser/semantic diagnostics for `dist_schedule(static[, chunk])` on `distribute parallel for`.

Important symbols/configuration:
- `RUN:` uses macOS x86_64 triple and both `-fopenmp` / `-fopenmp-simd`.
- `tmain<T,N>` creates dependent integral and non-integral expressions; `argv` supplies `char *` expressions to trigger type errors.
- `S1` forward declaration triggers “does not refer to a value”.

Dependencies/integration role:
- Validates that only `static` is accepted as schedule kind for `dist_schedule`.
- Checks optional chunk expression typing, duplicate clause rejection, extra-token warning behavior, and bad-expression parsing.
- Uses template instantiation so errors are checked both before and after substitution.

Risks:
- The `expected-error2`/`expected-error3` style count annotations are sensitive to exact duplication of diagnostics between template and non-template paths.
- Any change in accepted schedule syntax or recovery can cause broad failures.

Study notes:
- `dist_schedule` here is purely frontend syntax/type checking.
- Chunk must be integral or unscoped enum; pointer-typed conditional expressions are explicitly rejected.
