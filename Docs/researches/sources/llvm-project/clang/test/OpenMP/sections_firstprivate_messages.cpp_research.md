# Research: sources/llvm-project/clang/test/OpenMP/sections_firstprivate_messages.cpp

Source group: `group-005911-18b8de954fac`
Grouped report: `Docs/researches/groups/group-005911-18b8de954fac_research.md`

## `sources/llvm-project/clang/test/OpenMP/sections_firstprivate_messages.cpp`
Purpose: semantic diagnostic matrix for `sections firstprivate(...)`, covering syntax errors, invalid variable categories, accessibility/copyability constraints, and data-sharing rules.

Important symbols/configuration:
- Types are crafted to trigger specific failures:
  - `S1` incomplete type,
  - `S4`/`S5` with inaccessible copy ctors,
  - `S3`/`S6` valid copy behavior,
  - `h` and `A::x` marked `threadprivate`.
- `foomain<I, C>` and `main()` repeat many cases in template and non-template contexts.
- Also checks illegal sibling clauses such as `linear(i)` and `safelen(5)` on `sections`, plus malformed `allocate(...)` syntax.

Dependencies/integration role:
- Pure front-end semantic test using `-verify`; no runtime or IR assumptions.
- Confirms firstprivate eligibility rules against OpenMP data-sharing semantics:
  - must name variables,
  - variables must be shared in the enclosing context,
  - threadprivate/TLS vars are forbidden,
  - copy constructors must be accessible,
  - incomplete types are rejected.

Risks:
- Large diagnostic matrix is expensive to maintain when wording or rule ordering changes.
- Some notes depend on exact instantiation and access-control diagnostics.

Study notes:
- This is the best file here for the rule surface of `firstprivate` on `sections`.
- It distinguishes accepted cases clearly: arrays like `ba`, `ca`, `da`, statics, references, and shared vars can be valid, while private/reduction/threadprivate variables cannot.
