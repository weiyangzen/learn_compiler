# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-error.c

Source group: `group-005166-100d645e437f`
Grouped report: `Docs/researches/groups/group-005166-100d645e437f_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-error.c`

Purpose: large negative test suite for LASX builtin semantic validation. It checks that Clang rejects unsupported target usage, non-constant immediates, and out-of-range immediates across a broad set of LASX builtins.

Important symbols/configuration:
- `RUN` lines:
  - `-verify` for inline `expected-error` diagnostics
  - separate `FEATURE_CHECK` compile without `+lasx`, piped to `FileCheck`, to confirm missing-feature diagnostics
- Vector typedef matrix:
  - Signed/unsigned integer vectors from 8-bit to 64-bit
  - Floating vectors `v8f32`, `v4f64`
  - Alternate low-alignment typedefs like `_b`, `_h`, `_w`, `_d`
- Common validation pattern in each function:
  - one call below minimum immediate
  - one call above maximum immediate
  - one call with non-constant `var`
- Builtin families covered in the visible file include:
  - shifts/rotates: `xvslli_*`, `xvsrai_*`, `xvsrli_*`, `xvrotri_*`
  - bit-immediate ops: `xvbitclri_*`, `xvbitseti_*`, `xvbitrevi_*`
  - arithmetic/compare immediates: `xvaddi_*`, `xvsubi_*`, `xvmaxi_*`, `xvmini_*`, `xvseqi_*`, `xvslti_*`, `xvslei_*`
  - saturation and narrowing/rounding shift families
  - lane extract/insert/replicate ops
  - memory ops with offset/index constraints: `xvld`, `xvst`, `xvstelm_*`, `xvldrepl_*`
  - float lane pick ops: `xvpickve_d_f`, `xvpickve_w_f`

Dependencies:
- Clang’s LoongArch LASX builtin tables and semantic range metadata
- `-verify` diagnostic harness
- `FileCheck` for the feature-gate diagnostic

Integration role:
- Regression net for frontend Sema rules rather than backend codegen.
- Encodes the immediate ranges that effectively document the builtin ABI/encoding constraints Clang must enforce before IR generation.

Risks:
- Very large and repetitive; easy to drift when builtin signatures or ranges change.
- A typo in an `expected-error` comment can invalidate intent silently if not exercised as expected.
- The file proves diagnostic presence, not diagnostic quality beyond the matched text.
- Visible typo risk: one comment near `xvmini_h` has an extra `}` in the expected text, which is worth treating carefully during future edits.

Study notes:
- The alternate alignment typedefs are defined here but not visibly exercised much; they likely exist to support broader signature coverage within the full test style.
- This file is best read as a catalog of immediate constraints by instruction family; the range values reflect encoding width and lane-count rules.
