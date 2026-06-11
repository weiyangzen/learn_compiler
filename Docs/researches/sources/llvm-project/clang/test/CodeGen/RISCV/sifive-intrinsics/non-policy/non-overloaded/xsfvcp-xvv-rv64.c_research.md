# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xvv-rv64.c

Source group: `group-005713-89ef6ca53977`
Grouped report: `Docs/researches/groups/group-005713-89ef6ca53977_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xvv-rv64.c`

Purpose: focused RV64-only CodeGen coverage for `xvv` intrinsics, where an explicit destination vector `vd` is passed alongside `vs2`, a 64-bit scalar `rs1`, and `vl`. It verifies both side-effecting and value-returning `xvv` forms.

Important symbols/configuration:
- Single `RUN:` line targets `riscv64` only with `+v +zfh +xsfvcp`.
- Only one immediate macro is used: `p27_26 = 0b11`.
- Function families:
  - `__riscv_sf_vc_xvv_se_u64m{1,2,4,8}` for void `.se` forms.
  - `__riscv_sf_vc_v_xvv_se_u64m{1,2,4,8}` for returning `.se` forms.
  - `__riscv_sf_vc_v_xvv_u64m{1,2,4,8}` for returning non-`.se` forms.
- Checked LLVM intrinsics preserve the explicit destination operand in the signature, e.g. `(..., vd, vs2, rs1, vl)`.

Dependencies/integration role:
- Depends on `<sifive_vector.h>` for `vuint64m*` types and builtin declarations.
- Complements the larger `xsfvcp-xv.c` matrix by covering the explicit-destination `xvv` API surface, which has a different calling convention from plain returning `vv/xv/iv/fv` helpers.
- Locks down RV64 lowering for 64-bit vector/scalar combinations and the precise LLVM intrinsic spellings `llvm.riscv.sf.vc.xvv.*` and `llvm.riscv.sf.vc.v.xvv.*`.

Risks:
- Narrow scope: only RV64, only `u64`, only LMUL `m1/m2/m4/m8`.
- No RV32 counterpart, no narrower element types, no floating or immediate `xvv` variants, and no negative/diagnostic cases.
- As with the other file, this checks IR shape rather than emitted machine encoding.

Study notes:
- The key distinction from the first file is explicit `vd` threading through both void and returning forms.
- `.se` and non-`.se` remain separate intrinsic namespaces even when operand structure is otherwise identical.
- This file is a compact reference for how destination-carrying SiFive vector intrinsics are expected to lower on RV64.
