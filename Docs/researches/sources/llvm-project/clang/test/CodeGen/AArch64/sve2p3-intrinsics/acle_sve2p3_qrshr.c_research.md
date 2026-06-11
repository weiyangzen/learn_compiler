# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_qrshr.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_qrshr.c`
Purpose: tests saturating rounded shift-right narrow x2 intrinsics in SVE2.3: `svqrshrn`, `svqrshrun`, and unsigned forms. It focuses on tuple input lowering and immediate shift encoding.

Important symbols/configuration: `SVE_ACLE_FUNC(A1,A2,A3,A4)` concatenates the four name fragments; `ATTR` again tracks streaming mode. The checked IR shows `svint16x2_t`/`svuint16x2_t` passed as coerced struct pairs, reconstructed with `insertvalue`, unpacked with `extractvalue`, then lowered to `llvm.aarch64.sve.{s,u}qrshrn.x2` or `sqrshrun.x2` with constant shift `8`.

Dependencies/integration: depends on `<arm_sve.h>` tuple ABI and Clang’s coercion rules for x2 vector tuple types. The test validates ACLE naming, frontend ABI handling, and intrinsic selection together.

Risks/study notes: the tuple ABI details are the main thing to study here; the actual arithmetic path is trivial once unpacked. Because the checks include struct packing/unpacking, minor ABI or IR cleanup changes would invalidate many lines.
