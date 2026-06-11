# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/xmmintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/xmmintrin.h`
Purpose: PowerPC-specific compatibility layer that reimplements a large subset of x86 SSE/XMM intrinsics on `powerpc64`/`powerpc64le` using VMX/VSX so x86-oriented source can compile on Power targets.

Important symbols/configuration:
- Hard error unless `NO_WARN_X86_INTRINSICS` is defined; this header is intentionally opt-in.
- Active only on `__powerpc64__` plus `__linux__`, `__FreeBSD__`, or `_AIX`; otherwise `#include_next <xmmintrin.h>`.
- Defines `_MM_SHUFFLE`, `__m128`, `__m128_u`, `__v4sf`.
- Uses feature branches such as `_ARCH_PWR7`, `_ARCH_PWR8`, `_ARCH_PWR10`, and endian conditionals.

Dependencies:
- `altivec.h`, `mmintrin.h`, hosted-only `mm_malloc.h`.
- Extensive use of VMX/VSX builtins like `vec_ld`, `vec_perm`, `vec_sqrt`, `vec_rsqrte`, `vec_cmp*`, `vec_cts`, plus inline asm for some conversions, streaming stores, and pause-like behavior.

Integration role:
- Header-only ABI shim exposing Intel SSE names while translating semantics into Power vector operations.
- Mixes pure vector forms (`_mm_add_ps`) with scalar-lane-preserving forms (`_mm_add_ss`) implemented via `vec_splat` + `vec_sel` to preserve upper lanes.

Risks:
- Semantic gaps are explicitly acknowledged: MXCSR vs FPSCR/VSCR differences, NaN/exception behavior, and ordered/unordered compare mismatches.
- `_mm_ucomi*` and `_mm_comi*` are intentionally identical here due to backend limitations; comment marks this as a FIXME.
- Many operations depend on endian-sensitive permute masks and Power ISA level; portability bugs here would be subtle.
- Approximation intrinsics (`_mm_rcp_*`, `_mm_rsqrt_*`) map to estimate instructions, not exact division/sqrt.

Study notes:
- This file is mostly pattern-based lowering from SSE idioms to AltiVec/VSX idioms.
- Good landmarks: load/store family, scalar-lane-preserving arithmetic, compare families, conversion routines, MMX interop, and `_MM_TRANSPOSE4_PS`.
- Pay attention to where the wrapper preserves x86 lane layout through byte-permute tables and where it relies on fallback scalar C semantics.
