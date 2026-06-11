# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnb.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnb.c`
Purpose: verifies narrowing saturating right-shift bottom builtins `svqshrnb_n_*` for signed and unsigned inputs. It checks direct lowering to `llvm.aarch64.sve.{sqshrnb,uqshrnb}`.

Important symbols/configuration: shared `SVE_ACLE_FUNC` macro, overloaded-form support, C/C++ compilation, and `+sve +sve2` target gating. Immediate coverage is the same valid range pattern as sibling narrowing tests: `1` and the element-width maxima.

Dependencies/integration role: depends on `<arm_sve.h>` and Clang selecting the correct bottom-half narrowing intrinsics. This file complements `qrshrnb` by covering non-rounded saturation.

Risks/study notes: since all functions are one-line wrappers, the real value is in the `CHECK` lines documenting expected intrinsic names and type transitions. When comparing with `qrshrnb`, the only visible IR-family difference is `sqshrnb/uqshrnb` vs `sqrshrnb/uqrshrnb`.
