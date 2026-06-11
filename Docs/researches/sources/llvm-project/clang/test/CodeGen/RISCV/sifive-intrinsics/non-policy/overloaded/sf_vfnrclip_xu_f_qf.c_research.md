# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: overloaded non-policy coverage for unsigned float-to-int narrowing clip wrappers.

Important symbols/configuration:
- Uses `__riscv_sf_vfnrclip_xu_f_qf(...)`.
- Checks `llvm.riscv.sf.vfnrclip.xu.f.qf.*` and `.mask.*`.
- Default RM is again `7`; masked policy immediate is `3`.

Dependencies/integration role:
- Mirrors the signed file but validates unsigned result typing (`vuint8*`) and intrinsic namespace `xu`.

Risks:
- Signed/unsigned confusion in header generation or backend naming would surface here.
- Because signatures otherwise mirror the signed variant, copy/paste mistakes are a realistic failure mode.

Study notes:
- Useful paired reading with the signed file to isolate the effect of signedness on naming and types.
