# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: policy-aware non-overloaded coverage for unsigned narrowing-clip wrappers with default RM.

Important symbols/configuration:
- Uses explicit wrapper names like `__riscv_sf_vfnrclip_xu_f_qf_u8mf8_tu`.
- Checks `llvm.riscv.sf.vfnrclip.xu.f.qf.*`; policy immediate mapping matches the signed file.
- Default RM is `7`.

Dependencies/integration role:
- Confirms unsigned policy wrappers map to the unsigned intrinsic namespace while preserving policy semantics.

Risks:
- Same policy-immediate brittleness as the signed file, plus signed/unsigned namespace mixups.

Study notes:
- The policy behavior is identical to signed narrowing clip; only result signedness and intrinsic stem differ.
