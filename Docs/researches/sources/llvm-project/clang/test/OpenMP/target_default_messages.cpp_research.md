# Research: sources/llvm-project/clang/test/OpenMP/target_default_messages.cpp

Source group: `group-005920-5abaedc9621c`
Grouped report: `Docs/researches/groups/group-005920-5abaedc9621c_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_default_messages.cpp`
Purpose: negative diagnostic coverage for `default` on `target` across OpenMP 6.0 and 5.2.

Important symbols/configuration:
- RUN lines test both `-fopenmp` and `-fopenmp-simd` in 6.0 mode, plus 5.2 mode.
- In `OMP60`:
  - malformed syntax (`default`, `default(`, `default()`, missing `)`).
  - invalid argument `default(x)`.
  - semantic enforcement of `default(none)` requiring explicit mapping/data-sharing for `x`.
- In `OMP52`:
  - `default(firstprivate)` and `default(private)` on `target` are rejected as unexpected clauses.
  - `default(shared)` on `target teams distribute simd` is also rejected.

Dependencies/integration:
- Frontend parser + semantic diagnostics only.
- Uses `-verify` and `-Wuninitialized`, though the core assertions are OpenMP errors/notes.

Risks:
- Diagnostic strings are tightly matched.
- Version-gated behavior is easy to regress if clause availability tables change.

Study notes:
- This file captures the language-version transition: `default` on `target` is an OpenMP 6.0 feature, not valid in 5.2, and `default(none)` is enforced through explicit-mapping requirements rather than a softer warning.
