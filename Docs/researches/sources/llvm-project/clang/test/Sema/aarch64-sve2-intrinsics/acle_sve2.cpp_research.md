# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp/chunk-db22afbd737b-00001-of-00002_research.md` |
| 2 | 262144-386187 | `Docs/researches/chunks/sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp/chunk-db22afbd737b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-db22afbd737b-00001-of-00002`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp`

This is a Clang Sema regression test for AArch64 SVE2 ACLE intrinsics. The visible chunk verifies that many SVE2-only intrinsic declarations are rejected when compiling with only `+sve`, not `+sve2`.

**Purpose:**  
The test ensures Clang emits target-feature diagnostics for SVE2 intrinsics exposed through `<arm_sve.h>`. It checks both explicit intrinsic names, such as `svqadd_s8_z`, and overloaded forms, such as `svqadd_z`, under `SVE_OVERLOADED_FORMS`.

**Important configuration and symbols:**

- `// REQUIRES: aarch64-registered-target` restricts execution to builds with the AArch64 backend registered.
- Two `RUN:` lines invoke `%clang_cc1` with:
  - `-triple aarch64-none-linux-gnu`
  - `-target-feature +sve`
  - `-verify`
  - `-emit-llvm`
- The second run defines `SVE_OVERLOADED_FORMS` and uses `-verify=overload`.
- `SVE_ACLE_FUNC` abstracts intrinsic spelling:
  - Non-overloaded mode concatenates all name fragments.
  - Overloaded mode drops type fragments and keeps only the overloaded intrinsic name shape.
- Global scalar variables and pointer variables provide operands for scalar, lane, gather, scatter, and pointer-based intrinsic forms.
- `test(...)` contains the diagnostic matrix. It accepts `svbool_t pg` plus const pointers for signed, unsigned, and floating element types.

**Dependencies:**  
The file depends directly on Clang’s test harness, FileCheck-style `-verify` comments, the AArch64 target, and `<arm_sve.h>`. The visible code exercises SVE ACLE vector types and helpers including `svundef_*`, `svundef2_*`, predicate type `svbool_t`, and scalar typedefs like `int8_t`, `uint64_t`, and `float64_t`.

**Integration role:**  
This is a semantic frontend test, not a runtime test. It validates Clang’s builtin availability checking and diagnostic spelling for SVE2 ACLE intrinsics when the target lacks SVE2. It covers many operation families across signed and unsigned element widths, including saturating arithmetic, halving arithmetic, widening/narrowing operations, table lookup, bit-select variants, polynomial multiply, histogram/match intrinsics, while-read/write predicates, and non-temporal gather/scatter forms.

**Risks and maintenance notes:**

- The test is highly generated-looking and brittle to diagnostic wording changes, especially the exact feature strings like `sve,sve2` and `(sve,(sve2|sme))|sme`.
- Overloaded and non-overloaded expectations must stay paired; adding or renaming an intrinsic requires updating both `expected-error` and `overload-error`.
- Because the chunk compiles with `+sve` only, any intrinsic that becomes valid under plain SVE would invalidate the expected errors.
- The file is very large; localized edits should preserve the repetitive pattern and avoid manual drift between type variants.
- The provided chunk ends mid-test, so later coverage, closing braces, and any additional declarations are not visible here.

**Study notes:**  
Read each call as a feature-gating assertion: the call shape confirms the intrinsic is declared enough for semantic checking, while the adjacent `expected-error` asserts it is unavailable without SVE2 or SME. The `SVE_ACLE_FUNC` macro is central because the same source validates both explicitly typed ACLE names and overloaded ACLE names using separate verifier prefixes.

### Chunk 2: `chunk-db22afbd737b-00002-of-00002`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2.cpp`

This chunk is a Clang Sema test body for AArch64 SVE2 ACLE intrinsic availability diagnostics. It repeatedly calls SVE/SVE2 intrinsic wrappers through `SVE_ACLE_FUNC(...)` and pairs each call with `expected-error` plus `overload-error` comments, verifying that Clang rejects these intrinsics when the required target features are unavailable.

Important visible symbols and patterns:

- `SVE_ACLE_FUNC(name, type_suffix, pred_suffix, extra_suffix)` builds intrinsic names for both explicitly typed and overloaded ACLE forms.
- Test operands are synthetic values such as `pg`, `u32`, `u64`, `i64`, `svundef_u32()`, `svundef_u64()`, `svundef_f32()`, pointer aliases like `const_u16_ptr`, `u64_ptr`, `f64_ptr`.
- Diagnostics mostly require `(sve,(sve2|sme))|sme`; some gather/scatter and histogram forms require exactly `sve,sve2`.
- The visible coverage spans unsigned integer `u32`/`u64`, floating `f16`/`f32`/`f64`, predicate forms `_z`, `_m`, `_x`, scalar `_n_` variants, widening/narrowing operations, pairwise operations, table lookup, gather loads, scatter stores, and conversion intrinsics.

Dependencies and integration role:

- Depends on Clang’s test harness support for `expected-error` and the custom `overload-error` check prefix from the unseen file header.
- Depends on ACLE intrinsic declarations/macros and SVE vector helper values defined earlier in the file or included headers.
- Integrates with LLVM/Clang regression testing for semantic feature gating, especially overloaded intrinsic resolution and diagnostic wording for AArch64 SVE2/SME-related builtins.

Risks and maintenance notes:

- Diagnostic strings are exact and regex-like; changes to feature spelling, intrinsic naming, or overload diagnostics can break this test even if compiler behavior remains correct.
- The file is highly repetitive, so copy/paste mistakes are plausible. One visible example is comments for `svcvtnt_f16,_f32,_x` and `svcvtnt_f32,_f64,_x` expecting the `_m` diagnostic name, which may be intentional overload behavior but is worth checking against generated intrinsic signatures.
- Gather/scatter overload names vary subtly across `_base`, `_offset`, `_index`, signed/unsigned offset vectors, and element suffixes; these are high-risk areas for mismatched expected names.
- Because this is only the latter chunk, setup details such as RUN lines, macro definitions, typedefs, and enclosing target attributes are not visible and should not be assumed from this excerpt alone.

Study notes:

- Read each block as a matrix over element type and intrinsic family, not as hand-written application logic.
- The central behavior under test is “intrinsic is declared/known, but unavailable without required target features.”
- `_z`, `_m`, and `_x` forms exercise predication variants; `_n_` forms exercise scalar immediate/vector-scalar overloads.
- Non-temporal gather/load and scatter/store intrinsics are separated from arithmetic/logical intrinsics by stricter `sve,sve2` expectations in this chunk.
