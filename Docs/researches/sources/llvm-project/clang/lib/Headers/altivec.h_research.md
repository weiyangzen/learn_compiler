# Research: sources/llvm-project/clang/lib/Headers/altivec.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/altivec.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/altivec.h/chunk-d147287a7278-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/altivec.h/chunk-d147287a7278-00002-of-00003_research.md` |
| 3 | 524288-717455 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/altivec.h/chunk-d147287a7278-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d147287a7278-00001-of-00003`

## `sources/llvm-project/clang/lib/Headers/altivec.h` (chunk 1/3)

- Purpose: Clang’s PowerPC AltiVec/VSX compatibility header. It hard-fails unless `__ALTIVEC__` is enabled, then exposes the user-facing `vec_*` API as overloaded inline wrappers, builtin aliases, and a few semantic fixups for endian/ISA differences.
- Important symbols/configuration:
  - `__CR6_*` and `__VEC_CLASS_*` define predicate/result-class constants used by higher-level APIs.
  - `__ATTRS_o_ai` centralizes `__overloadable__` + `__always_inline__`, which is the core mechanism enabling many same-named `vec_*` overloads.
  - Feature gates drive API surface and implementation choice: `__VSX__`, `__POWER8_VECTOR__`, `__POWER9_VECTOR__`, `__POWER10_VECTOR__`, `__SIZEOF_INT128__`, `__powerpc64__`, `__LITTLE_ENDIAN__`, `__XL_COMPAT_ALTIVEC__`, `__FUTURE_VECTOR__`.
- Dependencies: only `<stddef.h>` at the header level, but it fundamentally depends on Clang vector types, `_Generic`, `__builtin_convertvector`, `__builtin_shufflevector`, and a large set of `__builtin_altivec_*` / `__builtin_vsx_*` intrinsics.
- Integration role: this is the front-end bridge between portable AltiVec source and LLVM lowering. It normalizes GCC/XL-style intrinsic spellings, exposes target-conditioned overloads, and emulates missing behavior where the ISA or frontend naming does not line up directly.
- Visible functionality in this chunk:
  - Permute / logical: `vec_perm`, `vec_and`, `vec_or`, `vec_andc`, `vec_nor`, `vec_nand`, `vec_eqv`, `vec_orc`, plus `vec_v*` instruction-name aliases.
  - Arithmetic / numeric helpers: `vec_abs`, `vec_abss`, `vec_absd`, `vec_add*`, `vec_adde*`, `vec_addc*`, `vec_adds*`, `vec_avg`, `vec_max`, `vec_min`, `vec_mul`, `vec_mule`, `vec_mulo`, `vec_mulh`, `vec_div`, `vec_dive`, `vec_madd`, `vec_msub`, `vec_nmadd`, `vec_nmsub`, `vec_msum`, `vec_msums`.
  - Comparison / search-ish helpers: `vec_cmpeq`, `vec_cmpne`, `vec_cmpnez`, `vec_cmpgt/ge/le/lt`, plus `vec_first_match_*`, `vec_first_mismatch_*`, `vec_cntlz_lsbb`, `vec_cnttz_lsbb`, `vec_parity_lsbb`.
  - Conversion / rounding: `vec_ctf`, `vec_ctd`, `vec_cts`, `vec_ctu`, `vec_ctsl`, `vec_ctul`, `vec_signed`, `vec_unsigned`, `vec_float`, `vec_double`, `vec_ceil`, `vec_floor`, `vec_roundp`, `vec_roundm`, `vec_insert_exp`.
  - Memory / lane-layout helpers: `vec_ld*`, `vec_lvx*`, `vec_lve*`, `vec_lvxl*`, `vec_xl_len`, `vec_xst_len`, `vec_lvsl`, `vec_lvsr`, merge/interleave/pack families.
- Risks:
  - Semantics are highly macro-dependent; the same public name may lower to a real instruction, a builtin sequence, or scalarized operators.
  - Endian handling is a recurring hazard. Many wrappers explicitly swap “even/odd” or reverse masks on little-endian systems.
  - Float/double logical ops are bitwise reinterpretations, not arithmetic/logical comparisons; callers need to treat them as raw-bit transforms.
  - Some fallbacks are visibly non-ISA-like, such as manual carry handling and scalarized division; behavior/perf can differ from hardware-native expectations.
  - This chunk contains at least one suspicious-looking cast in `vec_ldl(... vector pixel ...)` returning `(vector pixel short)`, unlike adjacent overloads; worth checking against the full file/tests.
- Study notes:
  - Read this file as a compatibility shim, not as business logic.
  - The pattern is consistent: generic `vec_*` name, sometimes mirrored by a `vec_v...` spelling, with target guards deciding whether Clang can map directly to a builtin.
  - For review/debugging, separate pure operator wrappers (`+`, `&`, `|`, `*`, `/`) from wrappers that exist to repair ISA/frontend mismatches. Those repair paths are where subtle bugs are most likely.

### Chunk 2: `chunk-d147287a7278-00002-of-00003`

## `sources/llvm-project/clang/lib/Headers/altivec.h`

**Purpose:** This chunk implements a large part of Clang’s PowerPC AltiVec/VSX intrinsic compatibility header as inline C/C++ overloads. It maps user-facing `vec_*` APIs and some `__builtin_altivec_*` aliases onto Clang PPC builtins, vector operators, `vec_perm`, and endian-specific shuffles.

**Important symbols and configuration:** Visible feature gates include `__VSX__`, `__POWER8_VECTOR__`, `__POWER9_VECTOR__`, `__POWER10_VECTOR__`, `__SIZEOF_INT128__`, `__powerpc64__`, `__XL_COMPAT_ALTIVEC__`, and `__LITTLE_ENDIAN__`. The chunk defines or aliases many intrinsic families: packing (`vec_pack`, `vec_packs`, `vec_packsu`, `vec_vpk*`), permutation/splat (`vec_perm`, `vec_vperm`, `vec_sld`, `vec_vsldoi`, `vec_splat`, `vec_vsplt*`), shifts/rotates (`vec_sl`, `vec_sr`, `vec_sra`, `vec_rl`, `vec_rlmi`, `vec_rlnm`, `vec_sll/srl/slo/sro`), floating rounding/sqrt (`vec_re`, `vec_rint`, `vec_round*`, `vec_sqrt`, `vec_rsqrte`, `vec_rsqrt`), selection/logic (`vec_sel`, `vec_vsel`, `vec_xor`, `vec_vxor`), stores/loads (`vec_st`, `vec_stvx`, `vec_ste`, `vec_stl`, `vec_vsx_ld`, `vec_vsx_st`), arithmetic (`vec_sub`, `vec_subs`, `vec_sube`, `vec_subc`, `vec_sum*`), unpacking (`vec_unpackh/l`, `vec_vupk*`), and CBEA-style helpers (`vec_extract`, `vec_insert`, `vec_lvlx/lvrx`, partial stores).

**Dependencies:** The code depends on Clang/GCC vector syntax (`vector type`, vector indexing, vector casts, vector arithmetic), PowerPC target builtins such as `__builtin_altivec_*`, `__builtin_vsx_*`, `__builtin_ppc_*`, and `__builtin_shufflevector`. Several wrappers depend on earlier local helpers visible here, especially `vec_perm`, `vec_xor`, `vec_ld`, `vec_ldl`, `vec_lvsl`, `vec_lvsr`, `vec_adde`, and `vec_addec`; some of those are referenced but not defined in this chunk.

**Integration role:** This header is a source-level ABI/API compatibility layer for PPC vector code. It preserves AltiVec intrinsic names, overload behavior, and endian-adjusted semantics while letting Clang lower operations to target-specific builtins or native vector operations. The many overloads are intentionally repetitive because C/C++ overload resolution and vector element signedness/bool/pixel types are part of the exposed interface.

**Risks and edge cases:** Endianness is the dominant correctness risk: many operations swap operands, invert permute masks, or reverse high/low meanings under `__LITTLE_ENDIAN__`. The `vec_perm` implementation is central; errors there affect packing, splats, loads/stores, and unaligned helpers. Several functions emulate behavior with vector indexing or `__builtin_shufflevector`, so constant-expression requirements and lane numbering must match Clang’s vector semantics. The visible `vec_rl` overloads for `vector __int128` appear to shift `__b` by `__a`, unlike narrower overloads where `__a` is the value and `__b` is the shift count; that deserves verification against surrounding tests/specs before touching. The chunk starts and ends mid-file, so referenced macros and helper definitions are not fully visible.

**Study notes:** Read this file by intrinsic family, not top-to-bottom. First understand `vec_perm`’s little-endian correction, then follow consumers like pack/splat/sld/lvlx. For architecture-gated sections, check generated-code tests across at least big-endian PPC, little-endian PPC64LE, VSX, POWER8, POWER9, and POWER10 targets. For changes, prefer adding focused compile/codegen tests for overload selection, lane order, and builtin lowering rather than relying on runtime-only coverage.

### Chunk 3: `chunk-d147287a7278-00003-of-00003`

## `sources/llvm-project/clang/lib/Headers/altivec.h`

This chunk is a large late section of Clang’s PowerPC AltiVec/VSX intrinsic compatibility header. It defines inline overloads and macros that expose IBM/GCC-style `vec_*` APIs on top of Clang builtins for vector stores, scalar promotion/splatting, predicates, endian-sensitive loads/stores, crypto, Power8/9/10 vector features, and future-vector extensions.

Important symbols and families:
- `vec_stvrxl`: store-right variable-length helpers built from `vec_perm`, `vec_lvlx`, `vec_lvsr`, and `vec_stl`.
- `vec_promote`: creates a vector with one scalar inserted at index `__b & mask`; supports 8/16/32-bit, float, and under `__VSX__`, double and 64-bit integer.
- `vec_splats`: scalar-to-vector splat overloads, including optional `__int128` under `__POWER8_VECTOR__ && __powerpc64__ && __SIZEOF_INT128__`.
- Predicate families: `vec_all_*` and `vec_any_*` for equality, ordered comparison, NaN/numeric tests, and floating-point unordered variants. These map to `__builtin_altivec_*_p` or `__builtin_vsx_*_p` with CR6 selector constants such as `__CR6_LT`, `__CR6_EQ`, and reverse variants.
- Crypto/Power8 helpers: `vec_sbox_be`, AES/SHA aliases, `vec_shasigma_be`, `vec_permxor`, `vec_pmsum_be`, `vec_gb`, `vec_gbb`, `vec_vbpermq`, `vec_bperm`, plus BCD helpers.
- Reversal/load/store utilities: `vec_reve`, `vec_revb`, `vec_xl`, `vec_xl_be`, `vec_xst`, `vec_xst_be`, `vec_xlds`, `vec_load_splats`.
- Power10-only APIs: mask extract/expand/count/generate helpers, `vec_pdep`, `vec_pext`, `vec_cfuge`, `vec_ternarylogic`, `vec_genpcvm`, `vec_clr_first`, `vec_clr_last`, masked count leading/trailing zero, vector modulo, doubleword shift macros, insert/extract high/low helpers, and `__int128` shifts.
- Future-vector APIs under `__FUTURE_VECTOR__`: compressed-weight/unpack helpers such as `vec_uncompresshn`, `vec_unpack_int4_to_bf16`, and related builtins.

Configuration is heavily conditional:
- `__VSX__` gates double, 64-bit lanes, VSX loads/stores, blend/permutation APIs, and many floating-point predicate implementations.
- `__POWER8_VECTOR__`, `__POWER9_VECTOR__`, `__POWER10_VECTOR__`, and `__FUTURE_VECTOR__` progressively expose newer ISA features.
- `__CRYPTO__` gates AES/SHA crypto builtins, while non-AES/SHA Power8 crypto-like helpers are exposed separately under `__POWER8_VECTOR__`.
- `__LITTLE_ENDIAN__` changes the builtin chosen, byte shuffle order, and “left/right/high/low” interpretations for endian-compatible APIs.
- `__SIZEOF_INT128__` and `__powerpc64__` control vector `__int128` overloads.

Dependencies are compiler-internal and ABI-sensitive: this code assumes Clang supports PowerPC vector types, vector subscripting, `_Generic`, `__builtin_shufflevector`, many `__builtin_altivec_*`, `__builtin_vsx_*`, and `__builtin_ppc_*` entry points, plus predefined target feature macros. The inline wrappers are part of the public header surface, so overload resolution, casts, and target macro guards directly affect user source compatibility.

Integration role: this header is the source-level compatibility layer between user AltiVec code and Clang’s lower-level builtin names. Most functions are `static __inline__` with `__ATTRS_o_ai`, so they are intended to disappear into generated instructions. Macros such as `vec_xld2`, `vec_xlw4`, `vec_xstd2`, and `vec_xstw4` alias newer spellings to common implementations.

Risks and sharp edges:
- Endianness handling is pervasive; swapped builtin choices or shuffle masks would silently change lane order.
- Predicate correctness depends on CR6 selector constants. Several “all” versus “any” forms use reverse or equality-condition selectors rather than explicit reductions.
- Fallbacks for unavailable instructions matter: e.g. 64-bit equality on Power7 uses xor plus 32-bit `vec_all_eq`; `vec_any_ne` may negate that fallback.
- Unaligned loads/stores use `aligned(1)` vector typedefs and pointer casts, which are intentional but ABI/codegen-sensitive.
- Some APIs use vector subscripting and scalar casts, especially `vec_promote`, `vec_xst_trunc`, and `vec_splati_ins`; lane numbering depends on endian rules in selected cases.
- `_Generic` macros select by the first argument type only, so mismatched vector argument types can produce surprising casts or diagnostics.

Study notes:
- Read predicate families by comparing three things: relation name, operand order, and CR selector. The implementation often expresses `<=`/`>=` via inverted `>` tests.
- For load/store APIs, separate “native unaligned” (`vec_xl`/`vec_xst`) from “big-endian semantic” (`vec_xl_be`/`vec_xst_be`) behavior.
- Power feature guards are part of the API contract; tests for this header need target triples and feature flags, not just normal C compilation.
- The visible chunk ends by `#undef __ATTRS_o_ai` and closing `__ALTIVEC_H`, indicating these definitions are near the end of the header.
