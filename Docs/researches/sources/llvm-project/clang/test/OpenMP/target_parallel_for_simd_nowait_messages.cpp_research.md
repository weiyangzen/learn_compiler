# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_nowait_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_nowait_messages.cpp`
Purpose: versioned diagnostics for `nowait` syntax on `target parallel for simd`.

Important symbols/configuration:
- `RUN:` matrix explicitly checks OpenMP 5.1, 5.2, and 6.0 behavior on macOS x86_64.
- Pre-6.0 expectations mostly treat parenthesized `nowait(...)` junk as extra trailing tokens; 6.0-and-later expects real clause-argument parsing errors.
- Also composes `nowait` with `device(-10u)` to ensure nearby clause parsing remains stable.

Dependencies/integration role:
- Tracks a grammar/diagnostic behavior change across OpenMP versions.
- Ensures `nowait` stays clause-compatible on the combined directive.

Risks:
- This file is specifically about evolving parser behavior; future spec-driven grammar updates may require another expectation split.

Study notes:
- Small but important for confirming how newer OpenMP treats accidental `nowait(expr)` forms.
