# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p10vector.c

Source group: `group-005171-fa96151dc886`
Grouped report: `Docs/researches/groups/group-005171-fa96151dc886_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p10vector.c`
- Purpose: broad Power10 vector builtin lowering test covering arithmetic, mask generation/extraction, string/insert/extract helpers, ternary logic, comparisons, lane replacement, truncating stores, 128-bit vector ops, and endian-dependent semantics.
- Configuration: `RUN:` lines compile with `-flax-vector-conversions=none`, `-target-feature +vsx`, `-target-cpu pwr10`, for BE ELF, LE ELF, and AIX XCOFF; checks use shared `CHECK` plus `CHECK-BE`/`CHECK-LE` prefixes.
- Important symbols/configuration:
  - Large global corpus of vector/scalar operands (`vuca`, `vulla`, `vui128a`, `vbi128a`, `fa`, `da`, pointer globals) to drive builtin overload resolution.
  - Arithmetic/lowering tests: `vec_mul`, `vec_div`, `vec_dive`, `vec_mulh`, `vec_mod`, `vec_mule`, `vec_mulo`, `vec_msumc`, `vec_rl`, `vec_rlnm`, `vec_rlmi`.
  - Bit/mask/string tests: `vec_extractm`, `vec_expandm`, `vec_cntm`, `vec_genbm/hm/wm/dm/qm`, `vec_stril/strir` and `_p` predicate forms, `vec_test_lsbb_*`.
  - Permute/blend/insert/extract tests: `vec_ternarylogic`, `vec_permx`, `vec_blendv`, `vec_insertl/inserth`, `vec_extractl/extracth`, `vec_replace_elt`, `vec_replace_unaligned`.
  - 128-bit-specific tests: shifts on `<1 x i128>`, signed/unsigned extend loads, `vec_signextq`, comparisons and `vec_any_*` / `vec_all_*` predicates on `vector __int128`.
- Dependencies: `<altivec.h>` and a wide set of LLVM PPC intrinsics such as `@llvm.ppc.altivec.vdives*`, `vmulh*`, `vextract*qm`, `vexpand*qm`, `@llvm.ppc.vsx.xxeval`, `xxpermx`, `xxblendv*`, `vins*`, `vextd*`, `vcmpequq`, `vcmpgt*q`, `vrlqnm`, `vrlqmi`, plus generic IR ops like `sdiv`, `udiv`, `srem`, `urem`, `shl`, `lshr`, `ashr`.
- Integration role: acts as a front-end ABI/codegen contract for new Power10 vector builtins and overloads, especially where endianness changes intrinsic choice or lane index encoding.
- Risks: this file is dense and exact-IR-oriented, so even harmless canonicalization changes can invalidate checks. Several tests rely on endian-specific byte offsets or lane insertion indices, making them fragile but valuable for catching regressions.
- Study notes: useful subthemes are (1) direct generic IR lowering vs PPC intrinsic lowering, (2) BE/LE inversion for left/right string and insert/extract helpers, and (3) how `vector __int128` support is represented as `<1 x i128>` plus predicate intrinsics.
