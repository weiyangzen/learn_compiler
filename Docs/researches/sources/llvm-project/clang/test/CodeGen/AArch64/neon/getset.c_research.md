# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/getset.c

Source group: `group-005111-97a54b92f71c`
Grouped report: `Docs/researches/groups/group-005111-97a54b92f71c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/getset.c`

- Purpose: broad CodeGen test matrix for NEON element extraction and scalar lane-copy wrappers: `vget_lane*`, `vgetq_lane*`, and scalar `vdup[b/h/s/d]_(lane|laneq)_*` forms, limited to builtins currently supported by ClangIR.
- Important configuration: same target gate as above, but `RUN:` uses `%clang_cc1 -triple arm64-none-linux-gnu -target-feature +neon -flax-vector-conversions=none`. That combination makes the target explicit, enables NEON, and prevents permissive vector conversions from hiding lowering issues. LLVM output is normalized with `mem2reg,sroa`; CIR and LLVM are both checked.
- Important symbols/configuration patterns:
  - Every test function is a tiny wrapper returning one lane from a vector argument.
  - Core expected LLVM op across most cases: `extractelement`.
  - Core expected CIR op across most cases: `cir.vec.extract`.
  - FP16 cases (`test_vget_lane_f16`, `test_vgetq_lane_f16`) additionally verify bit reinterpretation and `fpext` from `half` to `float32_t`.
  - Covered element families include unsigned/signed integers, `poly8_t`/`poly16_t`/`poly64_t`, `mfloat8_t`, `float32_t`, and `float64_t`.
- Dependencies: `<arm_neon.h>` supplies all vector/scalar ACLE types and wrappers. Test behavior depends on Clang builtin selection, CIR vector extraction support, LLVM vector element extraction, and AArch64 NEON target configuration.
- Integration role: this file is effectively a lowering contract for “lane read as scalar” operations across many ACLE surface spellings. It verifies that different API families with the same semantics converge on the same IR primitive rather than emitting target-specific instruction selection too early.
- Notable implementation detail:
  - Integer, polynomial, and most float/double cases reduce directly to `extractelement`.
  - FP16 is special because the public result type is `float32_t`; the test checks the lane is first extracted as raw 16-bit data/`half`, then widened.
  - Scalar `vdup*` lane builtins are intentionally modeled as extraction, not duplication, because their result is scalar.
- Risks:
  - Very brittle to IR spelling changes because nearly every function checks exact lane indices and exact extraction shape.
  - Coverage is semantic but not exhaustive: there are no negative tests for invalid lane constants or unsupported overload behavior.
  - CIR checks for many cases are intentionally lighter than LLVM checks; a CIR change could preserve the checked extraction op while still perturbing downstream LLVM details.
  - `mfloat8_t` checks are relatively shallow and in a few places do not assert a final `ret`, so they mainly validate extraction presence.
- Study notes: the file is best read as a taxonomy of NEON “read one lane” APIs. Group the functions by semantic shape rather than by name: 64-bit vs 128-bit vectors, integer/polynomial/floating element types, and direct extract vs FP16 extract-plus-widen. The origin comments matter because this file is a curated subset merged from older specialized tests.
