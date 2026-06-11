# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_hsubr.c

Source group: `group-005148-1da297d25f3e`
Grouped report: `Docs/researches/groups/group-005148-1da297d25f3e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_hsubr.c`
- Purpose: validates CodeGen for reverse half-subtract `svhsubr`, covering signed/unsigned types, `_z`/`_m`/`_x` policies, and scalar `_n_*` forms.
- Important symbols/configuration: same shared ACLE macro harness and C/C++ dual-mode compilation strategy as sibling files.
- Lowering patterns: normal `_z` and `_m` forms call `llvm.aarch64.sve.shsubr.*` or `uhsubr.*`; `_z` still zeroes inactive lanes first; scalar `_n_*` forms use vector splats before the intrinsic call.
- Reverse-order detail: `_x` forms do not call `shsubr/uhsubr` intrinsics directly in the checks shown. Instead, they lower through `llvm.aarch64.sve.shsub.u.*` or `uhsub.u.*` with operands swapped, and the scalar `_n_*_x` forms likewise place the splat operand first.
- Integration role: this file ensures Clang preserves reverse-subtract operand ordering at IR level while also selecting the proper inactive-lane policy intrinsic family.
- Risks/study notes: operand order is the main thing to audit here; because `_x` reverse cases are encoded via swapped `*.u.*` calls rather than explicit `*subr` intrinsics, mistakes can look superficially correct unless the checked operand positions are read carefully.
