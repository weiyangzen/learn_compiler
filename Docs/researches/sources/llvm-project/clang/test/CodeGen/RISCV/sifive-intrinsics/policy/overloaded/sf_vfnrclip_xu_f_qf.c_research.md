# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: Unsigned destination coverage for overloaded `__riscv_sf_vfnrclip_xu_f_qf_*` with default RM. Key symbols are the `u8mf8`..`u8m2` entrypoints and `llvm.riscv.sf.vfnrclip.xu.f.qf` / `.mask` intrinsics; the destination type flip is the main distinction from the signed file. Integration role is to confirm that unsigned output types route to the `xu` intrinsic family while keeping the same mask-policy conventions. Risk/study note: signed/unsigned mix-ups in header prototypes would be caught here only for these destination widths.
