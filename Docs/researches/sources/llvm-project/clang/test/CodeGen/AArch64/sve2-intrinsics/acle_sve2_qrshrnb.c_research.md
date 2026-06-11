# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnb.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnb.c`
Purpose: verifies immediate narrowing rounded saturating right-shift “bottom” builtins `svqrshrnb_n_*` for signed and unsigned inputs. Each wrapper checks direct lowering to `llvm.aarch64.sve.{sqrshrnb,uqrshrnb}` with fixed immediate values.

Important symbols/configuration: common `SVE_ACLE_FUNC` macro supports overloaded and non-overloaded ACLE names; `RUN` lines cover C and C++ with `+sve +sve2`. The tests use boundary-style immediates visible here: `1` and the element-width narrowing maxima (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and Clang’s emission of the narrowing intrinsics returning half-width element vectors packed into twice as many lanes. It acts as a direct front-end-to-LLVM IR conformance check for immediate encoding.

Risks/study notes: there is no negative/invalid-immediate coverage here, only valid encodings. The interesting detail is the type transition visible in IR: `nxv8i16 -> nxv16i8`, `nxv4i32 -> nxv8i16`, `nxv2i64 -> nxv4i32`, which is the core narrowing contract being locked down.
