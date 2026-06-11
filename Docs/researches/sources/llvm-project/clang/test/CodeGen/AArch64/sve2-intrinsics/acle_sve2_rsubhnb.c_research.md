# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsubhnb.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsubhnb.c`
- Purpose: Covers non-predicated rounding subtract-and-narrow bottom-half intrinsics `svrsubhnb` for signed/unsigned vector inputs and scalar-broadcast forms.
- Important symbols/config: standard overload macro and four `RUN` lines; `_n_` variants accept scalar second operands and rely on frontend scalar-to-vector splatting.
- Lowering details: checks `llvm.aarch64.sve.rsubhnb.*`; scalar forms build splats with `insertelement`/`shufflevector`; widening source widths `16/32/64` narrow to `8/16/32`.
- Dependencies/integration role: validates ACLE naming and scalar helper lowering for narrowing subtract operations, complementing the “top” merge instruction in the next file.
- Risks/study notes: signed and unsigned tests share intrinsic spellings, so bugs in source type routing could be subtle; there is no predication or behavioral confirmation of exact lane truncation beyond IR type/operand shape.
