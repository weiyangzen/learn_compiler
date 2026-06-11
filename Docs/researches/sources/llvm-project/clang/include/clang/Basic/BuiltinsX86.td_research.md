# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td/chunk-198be96aa2a2-00001-of-00002_research.md` |
| 2 | 262144-295415 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td/chunk-198be96aa2a2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-198be96aa2a2-00001-of-00002`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td`

**Purpose:** TableGen source defining Clang’s x86-specific builtin function database. It maps builtin names to C/C++ signatures plus metadata used by Clang builtin generation: target feature gating, required vector width, headers, language restrictions, and semantic attributes.

**Important symbols/configuration:** The file includes `clang/Basic/BuiltinsX86Base.td`, which supplies classes such as `X86Builtin`, `X86NoPrefixBuiltin`, and `X86LibBuiltin`. Definitions are mostly `def name : X86Builtin<"...signature...">` inside `let` scopes. Key metadata includes `Features`, `Header`, `Languages`, `Attributes`, `EnableOpenCLLong`, and `RequiredVectorWidth<N>`. Attributes visible here include `NoThrow`, `Const`, `Constexpr`, `RequireDeclaration`, and `NoReturn`.

**Builtin coverage in this chunk:** The visible portion spans low-level CPU/system builtins (`rdtsc`, `rdpmc`, flags access, fences, cache flush, `xsave`, `xgetbv`, `rdrand`, `rdseed`, `serialize`, `waitpkg`, `movdir64b`, `enqcmd`), MMX/SSE through AVX/AVX2, extensive AVX-512 families, BF16/FP16, VNNI, GFNI, AES/VAES, SHA, FMA, XOP, BMI/TBM/LWP, mask register operations, gather/scatter, compress/expand, conversion, reduction, and MSVC-compatible `intrin.h` library builtins.

**Dependencies/integration role:** This file is declarative input to LLVM TableGen for Clang’s builtin tables. The generated data likely drives builtin name lookup, signature checking, target-feature diagnostics, header exposure, constexpr eligibility, and lowering hooks elsewhere in Clang/LLVM. `X86LibBuiltin` entries connect public intrinsic-header APIs such as `xmmintrin.h`, `emmintrin.h`, `immintrin.h`, and `intrin.h` to builtin semantics, often requiring declarations.

**Risks:** Signature strings are ABI-sensitive: pointer vector types, mask integer widths, `_Constant` operands, and `_Float16`/`__bf16` element types must match intrinsic headers and backend expectations exactly. Feature strings combine required features with commas and alternatives with `|`; mistakes can expose illegal builtins or reject valid targets. `Const`/`Constexpr` on memory-touching or stateful instructions would be dangerous, while missing `RequiredVectorWidth` can allow invalid vector use under constrained targets. Some definitions are mechanically ported, increasing risk of duplicated inconsistencies across width variants.

**Study notes:** Read this as a registry, not executable logic. The main pattern is: feature scope plus attribute scope, then many builtin declarations sharing the same target requirements. Compare families by suffixes: `128`, `256`, `512`, `_mask`, `_maskz`, `_round_mask`, `mem_mask`, and scalar forms like `ss`, `sd`, `sh`. The chunk ends mid-definition in the `avxneconvert` section, so any notes about the complete file or remaining builtins should wait for chunk 2.

### Chunk 2: `chunk-198be96aa2a2-00002-of-00002`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsX86.td`

This chunk defines Clang X86 builtin declarations in TableGen form for late-file CPU feature groups. Each `def` maps a builtin name to a C-like prototype string via `X86Builtin` or `X86LibBuiltin`, guarded by `let Features` and annotated with attributes such as `NoThrow`, `Const`, `RequiredVectorWidth<N>`, and sometimes `RequireDeclaration`.

Important configuration patterns:

- `Features = "avxneconvert"` gates narrow conversion builtins such as `vcvtneeph2ps*`, `vcvtneoph2ps*`, and BF16/FP16 conversion forms.
- `Features = "avx512bf16,avx512vl|avxneconvert"` allows `vcvtneps2bf16*` under either AVX-512 BF16 plus VL, or AVX NE Convert.
- `Features = "sha512"` exposes SHA-512 vector message/round builtins requiring 256-bit vectors.
- `Header = "intrin.h", Languages = "ALL_MS_LANGUAGES"` declares MSVC-style `_Interlocked*64` library builtins with `RequireDeclaration`.
- `Features = "sm3"` and `Features = "sm4"` cover SM3/SM4 crypto vector builtins, with 512-bit SM4 forms additionally requiring `avx10.2,sm4`.
- A large `avx10.2` block adds BF16, FP16, FP8-ish byte conversion, min/max, compare, classify, reciprocal, scaling, exponent/mantissa, rounding, reduction, load/store, and arithmetic builtins.

Important symbols include:

- `vcvtneeph2ps128/256`, `vcvtneoph2ps128/256`, `vcvtneobf162ps128/256`: convert packed `_Float16`/`__bf16` vectors to `float`.
- `vcvtneps2bf16128/256`: convert `float` vectors to BF16 vectors.
- `vsha512msg1`, `vsha512msg2`, `vsha512rnds2`: SHA-512 vector operations.
- `_InterlockedAnd64`, `_InterlockedIncrement64`, `_InterlockedExchangeAdd64`, etc.: Windows/MS interlocked 64-bit intrinsic declarations.
- `vsm3msg1`, `vsm3msg2`, `vsm3rnds2`, `vsm4key4*`, `vsm4rnds4*`: Chinese cryptographic algorithm builtins.
- `vminmax*`: AVX10.2 min/max operations for BF16, FP16, FP32, FP64, including masked and rounded scalar/vector forms.
- `vcvt*ibs*`, `vcvt*iubs*`, `vcvtt*`: AVX10.2 conversions from BF16/FP16/FP32 to signed/unsigned integer-like unsigned vector storage types, with truncating and non-truncating variants.
- `vcvt2ps2phx*`, `vcvtbiasph2bf8*`, `vcvtbiasph2hf8*`, `vcvt2ph2bf8*`, `vcvt2ph2hf8*`, `vcvthf8_2ph*`, `vcvtph2bf8*`, `vcvtph2hf8*`: newer FP16/BF8/HF8 conversion builtin families.
- `vaddbf16*`, `vsubbf16*`, `vmulbf16*`, `vdivbf16*`, `vminbf16*`, `vmaxbf16*`: BF16 arithmetic.
- `vcmpbf16*`, `vfpclassbf16*`, `vcomisbf16{eq,lt,le,gt,ge,neq}`: BF16 comparison/classification.
- `vscalefbf16*`, `vrcpbf16*`, `vrsqrtbf16*`, `vgetexpbf16*`, `vreducebf16*`, `vrndscalebf16*`, `vgetmantbf16*`: BF16 math helper operations.

Dependencies visible in the chunk:

- TableGen classes/macros: `X86Builtin`, `X86LibBuiltin`, `NoThrow`, `Const`, `RequiredVectorWidth`, `RequireDeclaration`.
- Clang builtin prototype grammar: `_Vector<N, T>`, `_Constant int`, pointer forms, and builtin scalar types including `_Float16`, `__bf16`, `unsigned char`, `unsigned short`, `unsigned int`, and `int64_t`.
- Target feature strings drive availability and diagnostics.

Integration role:

This file is source metadata used by Clang’s builtin generation pipeline. These definitions determine builtin IDs, type checking signatures, feature gating, required vector width checks, and intrinsic declaration behavior for X86 targets. Header-facing intrinsic wrappers elsewhere can call these builtins only when the matching feature and vector width constraints are satisfied.

Risks and edge cases:

- Feature expressions are ABI/compiler-surface sensitive. A wrong `Features` string can expose an intrinsic under unsupported CPUs or hide it when valid.
- Mask argument widths must match vector lane counts: common patterns are `unsigned char` for 128-bit masks, `unsigned short` for 256-bit FP16/BF16/FP32 masks where needed, and `unsigned int` for 512-bit wider masks.
- `_Constant int` parameters imply compile-time immediate constraints; missing this marker would weaken semantic checking.
- `Const` is applied only to side-effect-free builtins. Load/store and some conversion forms omit it; misusing `Const` could enable invalid optimization.
- Pointer prototypes use vector pointer spellings such as `_Vector<8, __bf16 const *>`, which are unusual and must match the TableGen builtin parser’s expected syntax.
- The chunk starts mid-definition, so surrounding class declarations, earlier feature groups, and full file organization are not visible here.

Study notes:

- Read this chunk as declarative API surface, not implementation of instruction semantics.
- Most repeated families vary only by vector width, mask type, and lane type; comparing 128/256/512 forms is the fastest way to spot signature mistakes.
- AVX10.2 dominates this region and introduces broad BF16/FP16/FP8-related builtin coverage.
- The MS `_Interlocked*64` block is distinct from vector builtins: it is header/language-gated library builtin metadata rather than feature-gated SIMD metadata.
