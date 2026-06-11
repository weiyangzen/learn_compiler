# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_min.c

Source group: `group-005117-1711a3523ccd`
Grouped report: `Docs/researches/groups/group-005117-1711a3523ccd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_min.c`
Purpose: CodeGen regression test for SME2 `svmin` intrinsics across signed, unsigned, floating, and bfloat tuple forms.

Important symbols/configuration: Same structure as `acle_sme2_max.c`: `arm_sme.h`, overload macro, `__arm_streaming`, RUN lines for C/C++ and overloaded forms with `+sme +sme2 +sve-b16b16`. `FileCheck` expects `llvm.aarch64.sve.smin/umin/fmin.{single.}x2/x4.*`.

Dependencies/integration role: Verifies Clang’s ACLE-to-LLVM lowering for min operations and preserves ABI/coercion expectations for tuple arguments and returns in both C and C++ frontends.

Risks: Like the max test, this is structural coverage only. It does not test constant-folding, diagnostics, or runtime correctness, and all cases are happy-path wrappers that directly return a single intrinsic call.

Study notes: This file is effectively the min mirror of `max.c`. Type family determines intrinsic family: `smin`, `umin`, `fmin`; tuple width and scalar-vs-tuple source shape drive the `.single.x2/.x4` or `.x2/.x4` suffixes.
