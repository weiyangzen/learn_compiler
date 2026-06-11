# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512-reduceMinMaxIntrin.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512-reduceMinMaxIntrin.c`
Purpose: companion to the previous file, focused on min/max reductions for signed/unsigned integers and floating-point values, with masked variants and constexpr checks for integer cases.

Important symbols/configuration: same `RUN:` matrix and includes. Functions cover `_mm512_reduce_{max|min}_{epi64|epu64|pd|epi32|epu32|ps}` and masked equivalents. `CHECK` lines require `llvm.vector.reduce.smax/smin/umax/umin` for integers and `llvm.vector.reduce.fmax/fmin` with `nnan` for floating-point. Some functions include extra arithmetic (`+ ExtraAddOp`, `* ExtraMulOp`) to catch flag leakage.

Dependencies/integration role: validates that Clang selects the correct signed/unsigned reduction intrinsic and correct FP reduction flavor. It extends the AVX-512 reduction lowering surface to ordering-sensitive extrema operations.

Risks: floating min/max semantics are fragile around NaNs; the file explicitly checks `nnan`, so this test assumes the intrinsic contract permits that flag. Any frontend change in NaN-handling policy or reduction intrinsic selection will affect this file. Unsigned vs signed reduction mismatches would be easy to miss without tests like these.

Study notes: compare against `avx512-reduceIntrin.c`; together they define the full reduction-lowering policy. The main difference is the need to preserve signedness and FP NaN assumptions rather than just choosing an identity element.
