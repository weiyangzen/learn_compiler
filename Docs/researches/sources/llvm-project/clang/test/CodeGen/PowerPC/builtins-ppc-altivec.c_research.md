# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c/chunk-0491ce83083b-00001-of-00002_research.md` |
| 2 | 262144-270253 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c/chunk-0491ce83083b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0491ce83083b-00001-of-00002`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c`

**Purpose:** This is a Clang CodeGen regression test for PowerPC AltiVec C builtins and vector operator lowering. It compiles the same source for big- and little-endian PowerPC 32/64 targets and checks emitted LLVM IR with `FileCheck`.

**Configuration:** The positive runs use `%clang_cc1 -target-feature +altivec`, `-flax-vector-conversions=none`, and `-faltivec-src-compat=mixed`. Default `CHECK` covers big-endian triples; `CHECK-LE` covers little-endian triples. A negative `NO_ALTIVEC` run omits `+altivec` and expects `unknown type name 'vector'`.

**Important symbols:** The file defines global AltiVec vectors for all visible base families: `vector bool char`, signed/unsigned char, bool short, signed/unsigned short, `vector pixel`, bool/signed/unsigned int, and `vector float`. Matching `res_*` globals collect results. Scalar and pointer globals such as `param_sc_ld`, `param_i`, and `param_f` drive load/store and element insert/extract tests.

**Covered lowering:** Visible tests exercise a broad cross-section of AltiVec builtins: arithmetic (`vec_add`, `vec_sub`, `vec_mul`, saturating variants), comparisons and predicates (`vec_cmpeq`, `vec_cmpgt`, `vec_all_*`, `vec_any_*`), logic (`vec_and`, `vec_or`, `vec_xor`, `vec_sel`), conversion (`vec_ctf`, `vec_cts`, `vec_float`, `vec_signed`), memory/cache operations (`vec_ld`, `vec_lvx`, `vec_lde`, `vec_st`, `vec_ste`, `vec_dst*`, `vec_dss*`), permutation/packing/merge/unpack operations, shift/rotate operations, VSCR access, reciprocal/rounding/math estimate builtins, and GNU-style extensions such as `vec_extract`, `vec_insert`, `vec_promote`, and `vec_splats`.

**Endian-sensitive checks:** Several operations intentionally expect different intrinsics or shuffle construction on LE targets, especially `vec_mule`/`vec_mulo`, `vec_unpackh`/`vec_unpackl`, `vec_sld`, and sum/unpack paths that need extra `vperm`. These checks encode ABI/codegen expectations around element numbering and memory byte order.

**Integration role:** The test sits in Clang’s PowerPC CodeGen suite and protects the mapping from `<altivec.h>` overloaded builtins and vector operators to LLVM IR operations or `llvm.ppc.altivec.*` intrinsics. It also validates that bool vector operands interoperate with corresponding integer vector overloads under the selected source compatibility mode.

**Risks / fragility:** Many checks are order-sensitive and match raw IR spellings, so harmless IR canonicalization can break the test. Some calls only check broad operations like `add`, `xor`, `vperm`, or `store zeroinitializer`, which verifies lowering shape but not complete semantic equivalence. There is also a visible typo-like prefix comment `// CHECK-le:` that will not be consumed as `CHECK-LE`. Several splat-immediate cases are marked `TODO: add check`, leaving coverage gaps.

**Study notes:** Read this as a compatibility matrix: each group shows which overloads should resolve, which LLVM intrinsic or generic IR op should appear, and where LE reverses high/low or even/odd behavior. The visible chunk ends inside `test8` while checking optional byte/element reversal builtins, so later `vec_revb` coverage may continue outside this chunk.

### Chunk 2: `chunk-0491ce83083b-00002-of-00002`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-altivec.c`

Partial Clang CodeGen regression test for PowerPC AltiVec builtins. The visible chunk verifies emitted LLVM IR for several vector builtins under both default big-endian `CHECK` and little-endian `CHECK-LE` FileCheck prefixes.

Purpose: ensure Clang lowers selected AltiVec operations to the expected vector loads, stores, permutes, square-root reciprocal, and reciprocal-divide IR patterns.

Important symbols and covered tests:
- `test8` tail verifies `vec_revb(...)` byte-reversal lowering for vector element widths:
  - 16-bit vectors: `vbs`, `vs`, `vus` use shuffle mask `<1,0,3,2,...>`.
  - 32-bit vectors: `vbi`, `vi`, `vui`, `vf` use mask `<3,2,1,0,7,6,...>`.
  - Expected lowering includes `@llvm.ppc.altivec.vperm`.
  - Little-endian checks additionally expect a splat `-1` mask and `xor <16 x i8>` before `vperm`, reflecting endian-specific mask adjustment.
- `test9` verifies `vec_xl(offset, pointer)` unaligned vector loads:
  - Loads have `align 1`.
  - Covered result types include `<16 x i8>`, `<8 x i16>`, `<4 x i32>`, and `<4 x float>`.
- `test10` verifies `vec_xst(vector, offset, pointer)` unaligned vector stores:
  - Stores have `align 1`.
  - Same major vector element families as `test9`.
- `test_rsqrtf` verifies `vec_rsqrt(a)` lowering for `vector float`:
  - Emits `call fast <4 x float> @llvm.sqrt.v4f32`.
  - Emits `fdiv fast` of splat `1.0` by the square-root result.
- `test_recipdivf` verifies `vec_recipdiv(a, b)` lowering:
  - Emits a `fast` vector floating-point divide.

Dependencies and integration:
- This is a Clang LLVM IR CodeGen test, driven by FileCheck comments.
- It depends on Clang’s PowerPC AltiVec builtin headers/type support and LLVM PowerPC intrinsic naming, especially `llvm.ppc.altivec.vperm`.
- The test integrates with LLVM’s lit test suite; correctness is defined by matching generated IR patterns, not by executing code.

Risks and maintenance notes:
- Checks are sensitive to IR spelling and optimization/lowering changes, such as intrinsic names, vector constants, temporary naming, and `fast` math flags.
- The `vec_revb` checks encode exact byte masks, so any semantic or canonicalization change in endian handling can require careful update.
- `align 1` on `vec_xl`/`vec_xst` is behaviorally important; accidentally strengthening alignment would change the tested ABI/codegen contract for unaligned vector memory access.
- The chunk starts mid-function, so earlier declarations, RUN lines, target options, and variable definitions are not visible and should not be assumed beyond the names used here.
