# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: tests overloaded non-policy signed float-to-int narrowing clip wrappers for `xsfvfnrclipxfqf`.

Important symbols/configuration:
- `RUN` enables `+v` and `+xsfvfnrclipxfqf` on `riscv64`.
- Calls to `__riscv_sf_vfnrclip_x_f_qf(...)` are overloaded by vector type and mask presence.
- Unmasked forms check lowering to `llvm.riscv.sf.vfnrclip.x.f.qf.*` with rounding-mode immediate `i64 7`.
- Masked forms check `.mask` intrinsics and policy immediate `i64 3`.

Dependencies/integration role:
- Verifies header-side C overloading resolves to the correct builtin and LMUL-specific intrinsic signature.
- Ensures mask types (`vbool64_t` ... `vbool4_t`) line up with result vector types.

Risks:
- Overload resolution bugs would silently select wrong element widths or mask shapes.
- The default RM value `7` is implicit API behavior; if the header changes, this file catches it.

Study notes:
- Result types are `vint8*`; sources are `vfloat32*`, so this specifically exercises quad-float narrowing to 8-bit signed outputs.
- `poison` maskedoff in checks indicates non-policy unmasked wrappers do not preserve old destination values.
