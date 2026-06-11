# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunb.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunb.c`
Purpose: tests `svqrshrunb_n_*`, the signed-input to unsigned-output narrowing rounded saturating right-shift bottom intrinsics. It validates lowering to `llvm.aarch64.sve.sqrshrunb.*`.

Important symbols/configuration: same ACLE name-construction macro and C/C++ plus overloaded-form matrix. Immediate coverage again uses `1` and the maximum narrowing shift for each source width (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and on Clang selecting the signed-to-unsigned narrowing intrinsic family rather than signed-signed or unsigned-unsigned variants. This file isolates the signed-source/unsigned-result conversion path.

Risks/study notes: because all cases are immediate-only and unpredicated, the main regression surface is intrinsic family selection and result type. The IR signatures clearly show the signed wide input type and unsigned narrow return type even though LLVM vector element types are just integers.
