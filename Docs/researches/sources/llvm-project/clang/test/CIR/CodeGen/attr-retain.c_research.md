# Research: sources/llvm-project/clang/test/CIR/CodeGen/attr-retain.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-retain.c`
Purpose: verifies `retain` attribute handling by forcing symbols into `@llvm.used`, and interaction with `used` for internal symbols via `@llvm.compiler.used`.

- Configuration: CIR and LLVM checks on `x86_64-unknown-linux-gnu`.
- Important symbols: retained globals `c0`, `g0`, `g1`, `g3`; retained functions `f0`, `f2`.
- Dependencies/integration: checks synthesis of metadata globals rather than user IR bodies.
- Key behaviors: `retain` contributes to `llvm.used`; `used, retain` on internal symbols also contributes to `llvm.compiler.used`; ordering of array members is fixed in the check.
- Risks: fragile because metadata array order is asserted exactly; semantics depend on backend retention conventions, not runtime behavior.
- Study notes: useful as a minimal map of when Clang chooses `llvm.used` vs `llvm.compiler.used`.
