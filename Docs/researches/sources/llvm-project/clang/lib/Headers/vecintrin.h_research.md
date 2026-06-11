# Research: sources/llvm-project/clang/lib/Headers/vecintrin.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/vecintrin.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/vecintrin.h/chunk-0c415bd42ff3-00001-of-00002_research.md` |
| 2 | 262144-429293 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/vecintrin.h/chunk-0c415bd42ff3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0c415bd42ff3-00001-of-00002`

## `sources/llvm-project/clang/lib/Headers/vecintrin.h`

Partial view of Clang’s IBM z/Architecture vector intrinsic header. It is enabled only for `__s390x__` with `__VEC__`, and exposes overloaded `vec_*` APIs that lower to Clang/GCC-style s390 vector builtins or inline vector operations.

Purpose:
- Provides C/C++ callable vector intrinsics for 128-bit s390 vector types: signed/unsigned integer vectors, `__bool` vectors, `float` gated by `__ARCH__ >= 12`, `double`, and some `__int128` forms gated by `__ARCH__ >= 15`.
- Wraps target builtins such as `__builtin_s390_vperm`, `vll`, `vstl`, `vceq*`, `vch*`, `verll*`, `vsl*`, etc., with overloaded names matching the `vec_*` intrinsic surface.

Important symbols and configuration:
- Header guard: `_VECINTRIN_H`.
- Attribute helpers:
  - `__ATTRS_ai`: `always_inline`
  - `__ATTRS_o`: `overloadable`
  - `__ATTRS_o_ai`: overloaded and always-inline
- Compile-time argument validators:
  - `__constant`
  - `__constant_range`
  - `__constant_pow2_range`
- Architecture feature gates:
  - `__ARCH__ >= 12`: float vector operations, byte-permute helpers, reverse-load/store length helpers, newer logical ops.
  - `__ARCH__ >= 15`: 128-bit compare/unpack/count/evaluate/blend helpers and element-mask generation.

Major visible intrinsic families:
- Element access and construction: `vec_extract`, `vec_insert`, `vec_promote`, `vec_insert_and_zero`, `vec_load_pair`, `vec_splats`, `vec_splat`, `vec_splat_s*`, `vec_splat_u*`.
- Permutation and rearrangement: `vec_perm`, `vec_permi`, `vec_revb`, `vec_reve`, `vec_mergeh`, `vec_mergel`, `vec_pack`, `vec_sld`, beginning of `vec_sldw`.
- Loads/stores: `vec_xl`, `vec_xst`, deprecated aliases `vec_xld2`, `vec_xlw4`, `vec_xstd2`, `vec_xstw4`, boundary/length loads and stores such as `vec_load_bndry`, `vec_load_len`, `vec_store_len`, `vec_load_len_r`, `vec_store_len_r`.
- Gather/scatter: `vec_gather_element`, `vec_scatter_element`, with constant lane index constraints.
- Masks and selection: `vec_sel`, `vec_genmask`, `vec_genmasks_*`, `vec_gen_element_masks_*`, `vec_blend`.
- Comparisons and predicates: `vec_cmpeq`, `vec_cmpge`, `vec_cmpgt`, `vec_cmple`, `vec_cmplt`, plus many `vec_all_*` and `vec_any_*` reductions driven by s390 condition-code builtins.
- Bitwise/logical operations: `vec_and`, `vec_or`, `vec_xor`, `vec_andc`, `vec_nor`, and arch-12-gated `vec_orc`, `vec_nand`, `vec_eqv`.
- Bit counting/rotates/shifts: `vec_cntlz`, `vec_cnttz`, `vec_popcnt`, `vec_rl`, `vec_rli`, `vec_rl_mask`, `vec_sll`, `vec_slb`.

Dependencies:
- Clang vector extension types: `__vector`, `__bool`, and vector subscripting.
- Clang overload support via `__attribute__((__overloadable__))`.
- s390 target builtins, especially `__builtin_s390_*`.
- Generic Clang builtins: `__builtin_memcpy`, `__builtin_shufflevector`, `__builtin_elementwise_popcount`, `__builtin_constant_p`.
- Correct target macro environment: `__s390x__`, `__VEC__`, and `__ARCH__`.

Integration role:
- This is a target header in Clang’s builtin headers, not a normal library implementation. Most functions are `static inline`; several APIs use `extern` overloaded prototypes only to establish type checking and constant constraints, then redefine the public name as a macro that emits a builtin.
- It directly shapes generated machine code: calls generally disappear into target builtins, vector operators, or memcpy-based load/store IR.
- Deprecated overloads preserve source compatibility with older intrinsic spellings or bool-vector combinations.

Risks and gotchas:
- Many APIs require compile-time constants. Violations are diagnosed through `enable_if` attributes rather than runtime checks.
- Lane indices differ by element width and are sometimes masked dynamically, while other APIs require constant ranges.
- Numerous casts reinterpret vector element types, including bool/integer/floating-point forms; changes can silently affect bit-level semantics.
- Predicate helpers depend on s390 condition-code values such as `0`, `3`, `<= 1`, and `!= 0`; these mappings are easy to break if refactored mechanically.
- Several load/store helpers use byte offsets via `(char *)` plus `__builtin_memcpy`, which intentionally avoids ordinary typed load/store assumptions.
- This chunk ends mid-`vec_sldw`; behavior after that point is not visible here.

Study notes:
- Read this header as a compatibility and lowering layer: overloaded public names normalize many C types into a smaller set of s390 builtins.
- The repeated signed/unsigned/bool overload pattern is deliberate; it preserves source-level type behavior while frequently lowering through unsigned vector builtins.
- For ABI or binary-tooling study, focus on builtin calls and vector casts rather than function symbols, since most definitions inline or macro-expand away.

### Chunk 2: `chunk-0c415bd42ff3-00002-of-00002`

## `sources/llvm-project/clang/lib/Headers/vecintrin.h`

This chunk is the latter part of Clang's s390/z vector intrinsic header. It exposes overloaded C/C++ vector APIs such as `vec_sral`, `vec_srl`, arithmetic helpers, floating-point conversion/rounding helpers, string/search intrinsics, and architecture-gated facilities for newer IBM Z vector extensions. Most definitions are `static inline` wrappers over `__builtin_s390_*`, preserving vector element types through casts.

Important symbols and patterns:
- Shift/slide APIs: `vec_sldw`, `vec_sldb`, `vec_srdb`, `vec_sral`, `vec_srab`, `vec_srl`, `vec_srb`.
- Arithmetic/reduction APIs: `vec_abs`, `vec_nabs`, `vec_max`, `vec_min`, `vec_addc`, `vec_adde`, `vec_addec`, `vec_subc`, `vec_sube`, `vec_subec`, `vec_avg`, `vec_sum`, `vec_sum2`, `vec_sum4`, `vec_checksum`.
- Multiply/GF APIs: `vec_gfmsum`, `vec_gfmsum_accum`, `vec_mladd`, `vec_mhadd`, `vec_meadd`, `vec_moadd`, `vec_mulh`, `vec_mule`, `vec_mulo`, `vec_msum`.
- Floating-point APIs: `vec_madd`, `vec_msub`, `vec_nmadd`, `vec_nmsub`, `vec_sqrt`, `vec_double`, `vec_float`, `vec_signed`, `vec_unsigned`, `vec_round*`, `vec_ceil`, `vec_floor`, `vec_trunc`, `vec_rint`.
- String/search APIs: `vec_cp_until_zero`, `vec_*_idx`, `vec_*_cc`, `vec_find_any_*`, `vec_search_string*_cc`.
- FP classification masks: `__VEC_CLASS_FP_*`.

Configuration is driven mainly by `__ARCH__`:
- `>= 12`: many single-precision FP operations, FP data-class testing, `vec_msum`, some float shift-byte overloads.
- `>= 13`: `vec_sldb`, `vec_srdb`, `vec_float`/`vec_signed`/`vec_unsigned` for float/int, string search intrinsics.
- `>= 14`: FP16 conversion/rounding macros.
- `>= 15`: 128-bit and long-long multiply/average extensions.

Dependencies are compiler-provided: s390 vector builtins, Clang vector extensions (`__vector`, `__bool`, `__builtin_convertvector`, `__builtin_shufflevector`), and local header macros such as `__ATTRS_o_ai` and `__constant_range`. The file ends by undefining its helper macros and emits `#error "Use -fzvector to enable vector extensions"` when vector extensions are unavailable.

Integration role: this is a target ABI/compiler interface layer. User code includes it to call portable-looking `vec_*` functions, while Clang lowers them directly to IBM Z vector builtins/instructions. The overload sets and macros are part of source compatibility, including many explicitly deprecated prototypes.

Risks and study notes:
- Many overloads rely on casts through `__vector unsigned char` or scalar `unsigned __int128`; mistakes here would silently alter lane interpretation.
- Macro wrappers like `vec_sldb`, `vec_srdb`, `vec_msum`, and `vec_fp_test_data_class` use `__typeof__` plus builtin dispatch, so argument evaluation and constant-range requirements matter.
- Deprecated prototypes are still present for compatibility; removing them would likely break existing code.
- Architecture guards are semantically important: exposing a wrapper on the wrong `__ARCH__` level could produce unsupported instruction selection.
- Several FP rounding helpers use immediate mode constants; comments note which operations may or may not trigger IEEE inexact exceptions.
