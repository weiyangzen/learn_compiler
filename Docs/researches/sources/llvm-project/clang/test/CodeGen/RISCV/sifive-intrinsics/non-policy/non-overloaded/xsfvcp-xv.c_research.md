# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xv.c

Source group: `group-005713-89ef6ca53977`
Grouped report: `Docs/researches/groups/group-005713-89ef6ca53977_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xv.c`

Purpose: exhaustive Clang CodeGen regression coverage for SiFive `+xsfvcp` non-policy, non-overloaded intrinsics across RV32 and RV64. The file verifies that typed C wrappers from `<sifive_vector.h>` lower to the expected `llvm.riscv.sf.vc.*` intrinsics after `mem2reg`, with exact vector shapes and `size_t` width.

Important symbols/configuration:
- `RUN:` lines compile twice with `-target-feature +v +zfh +xsfvcp`, once for `riscv32`, once for `riscv64`, then pipe through `opt -passes=mem2reg` and `FileCheck`.
- Macros pin immediate operands used in intrinsic lowering: `p27_26 = 0b11`, `p26 = 0b1`, `p11_7 = 0b11111`, `simm5 = 10`.
- Test families are systematic:
  - `__riscv_sf_vc_vv_*` and `__riscv_sf_vc_v_vv_*` for vector-vector forms.
  - `__riscv_sf_vc_xv_*` and `__riscv_sf_vc_v_xv_*` for scalar-integer plus vector forms.
  - `__riscv_sf_vc_iv_*` and `__riscv_sf_vc_v_iv_*` for immediate forms.
  - `__riscv_sf_vc_fv_*` and `__riscv_sf_vc_v_fv_*` for floating-scalar forms.
- The `.se` suffix is consistently tested as a distinct lowering path from the non-`.se` form.
- Coverage spans unsigned element widths and LMULs visible here: `u8/u16/u32/u64` across `mf*` to `m8`, plus `_Float16`, `float`, and `double` scalar operands where type-compatible.

Dependencies/integration role:
- Depends on `sifive_vector.h` declaring the builtin-style APIs and vector typedefs such as `vuint8mf8_t`.
- Acts as a frontend-to-LLVM ABI contract for the vendor extension: intrinsic name mangling, operand order, immediate materialization, vector type scaling, and RV32/RV64 integer-width selection are all locked down here.
- The checks make the mapping explicit, e.g. RV32 uses `...i32(...)`/`vl: i32`, RV64 uses `...i64(...)`/`vl: i64`.

Risks:
- Highly repetitive and auto-generated, so broad coverage exists but readability is low; a generator bug could stamp the same mistake across many cases.
- Verifies LLVM IR call shape only, not final instruction encoding, assembler syntax, execution semantics, or diagnostics.
- Uses only one value for each immediate field, so boundary behavior for immediates is not exercised.
- No masked/policy behavior is covered despite extension sensitivity to operand conventions.

Study notes:
- Naming pattern is the main thing to learn: C intrinsic suffixes encode operand mode and type, and the checked LLVM intrinsic mirrors that structure closely.
- `void` APIs correspond to side-effecting `llvm.riscv.sf.vc.*` calls; `v_` APIs return a vector and check the return type exactly.
- This file is useful as a catalogue of expected operand ordering for `vv`, `xv`, `iv`, and `fv` forms under both 32-bit and 64-bit targets.
