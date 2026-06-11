# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-shift-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-shift-ops.c`

- Purpose: exhaustive negative sema matrix for SVE shift operators `<<` and `>>`.
- Important symbols: `lshift` and `rshift`; operands cover all SVE integer, floating, and predicate types plus scalar `float`/`double` literals.
- Configuration: `clang_cc1 -verify -triple aarch64-none-linux-gnu -target-feature +sve -fsyntax-only` with target registration requirement.
- Visible rules being locked in:
  - Vector-by-vector shifts across SVE types are rejected as invalid binary expressions.
  - Floating operands on either side produce “used type ... where integer is required”.
  - `svbool_t` is invalid in shift expressions.
  - Scalar FP literals (`0.f`, `0.`) are explicitly rejected as shift operands too.
- Integration role: regression protection around Clang’s integer-required checks and SVE vector operator exclusions.
- Risks/study notes:
  - This file is extremely repetitive but valuable because it distinguishes two diagnostic classes: generic invalid-expression rejection versus “integer required”.
  - There are no positive cases, so the file documents forbidden combinations rather than the allowed shift model.
