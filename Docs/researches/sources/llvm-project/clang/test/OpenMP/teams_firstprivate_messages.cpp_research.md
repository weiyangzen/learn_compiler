# Research: sources/llvm-project/clang/test/OpenMP/teams_firstprivate_messages.cpp

Source group: `group-006013-65591250ce57`
Grouped report: `Docs/researches/groups/group-006013-65591250ce57_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_firstprivate_messages.cpp`

- Purpose: semantic and parser diagnostic coverage for `#pragma omp teams firstprivate`, including malformed clause syntax and invalid variable categories.
- Configuration surface: compiled under both `-fopenmp` and `-fopenmp-simd` with `-verify`; diagnostics are the test oracle. `-Wuninitialized` is enabled so clause capture of an uninitialized local is checked.
- Important symbols:
  - `xxx(int argc)` checks warning behavior for uninitialized `fp` used in `firstprivate(fp)`.
  - `struct S1`, `S2`, `S3`, `S4`, `S5` model incomplete types, const objects, arrays, and inaccessible copy constructors.
  - `h` and `A::x` are `threadprivate`, making them illegal in `firstprivate`.
  - `main(...)` enumerates parser errors, semantic rejections, and accepted cases.
- Dependencies visible in source: OpenMP clause parsing, C++ access control, forward declarations, `threadprivate`, references, arrays, and `allocate(...)` clause parsing on the same directive.
- Integration role: guards Clang’s front-end diagnostics for `teams firstprivate` before lowering/codegen. It ensures OpenMP clause validation stays aligned with language rules and OpenMP restrictions.
- Key observed accept/reject rules:
  - Syntax errors are checked for missing parentheses, empty lists, trailing commas, and non-variable expressions.
  - Incomplete types (`S1`/`a`) are rejected.
  - Arrays (`ba`, `ca`, `da`), const objects (`b`, `c`, `d`, `f`), static data (`m`), and reference `j` are accepted here.
  - Objects requiring inaccessible copy constructors (`e`, `g`) are rejected.
  - `threadprivate` / thread-local entities (`h`, `B::x`) cannot be `firstprivate`.
  - A variable already `private(i)` on the same directive cannot also be `firstprivate(i)`.
- Risks: this file is tightly coupled to exact diagnostic wording and note placement; small parser wording changes will break it. Mixed parser and semantic failures on one line also make maintenance delicate.
- Study notes: useful as a compact matrix of what Clang treats as a valid `firstprivate` operand in `teams`. The accepted `allocate(...)` parsing is also being tested incidentally alongside `firstprivate`.
