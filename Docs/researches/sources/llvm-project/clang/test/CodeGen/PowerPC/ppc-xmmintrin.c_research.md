# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-xmmintrin.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-xmmintrin.c`
Purpose: Large SSE/XMM compatibility test ensuring `<xmmintrin.h>` intrinsic wrappers lower to PowerPC vector/VSX/Altivec operations.

Important symbols/configuration: Many `test_*` functions cover arithmetic, comparisons, conversions, loads/stores, shuffles, moves, masks, reciprocals, sqrt, transpose, fences, and prefetch. Runs span ppc64/ppc64le Linux/FreeBSD/AIX, `pwr8` and `pwr10`, C and C++ syntax. Endianness-specific selector tables `_mm_shuffle_pi16.__permute_selectors` and `_mm_shuffle_ps.__permute_selectors` are checked.

Dependencies: `<xmmintrin.h>`, Altivec/VSX builtins like `vec_sel`, `vec_perm`, `vec_splat`, PPC intrinsics such as `llvm.ppc.altivec.vcfsx`, `llvm.ppc.bpermd`, `vec_extractm`, and inline asm for some scalar conversions.

Integration role: Validates Clang’s x86-on-PPC intrinsic emulation layer and ABI-sensitive vector codegen, including scalar-lane preservation semantics and endian-aware shuffle behavior.

Risks: Extremely brittle to helper naming, intrinsic selection, and IR shape. Scalar `*_ss` variants depend on lane-splat/select idioms; endian and CPU-feature differences (`pwr10` fast paths) are intentionally observable.

Study notes: The file is best read by category: lane-preserving scalar ops, full-vector ops, integer MMX-style 64-bit pack/unpack ops, and special ABI/endianness cases. It shows how many x86 intrinsics are header-level compositions rather than target-native instructions.
