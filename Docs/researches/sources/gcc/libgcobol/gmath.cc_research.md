# Research: sources/gcc/libgcobol/gmath.cc

## Purpose
`gmath.cc` implements the libgcobol runtime arithmetic engine that parser-generated code calls for COBOL `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, and exponentiation. The file is responsible for mixed fixed-point and floating-point execution, COBOL rounding behavior, `ON SIZE ERROR` preservation semantics, and mapping arithmetic failures onto runtime exception codes.

## Important APIs and Data Structures
- Exported entry points are C-linkage runtime hooks such as `__gg__pow`, `__gg__process_compute_error`, `__gg__add_fixed_phase1`, `__gg__addf1_fixed_phase2`, `__gg__fixed_phase2_assign_to_c`, `__gg__add_float_phase1`, `__gg__addf1_float_phase2`, `__gg__float_phase2_assign_to_c`, `__gg__addf3`, `__gg__subtractf1_fixed_phase2`, `__gg__subtractf2_fixed_phase1`, `__gg__subtractf1_float_phase2`, `__gg__subtractf2_float_phase1`, `__gg__subtractf3`, `__gg__multiplyf1_phase1`, `__gg__multiplyf1_phase2`, `__gg__multiplyf2`, `__gg__dividef1_phase2`, `__gg__dividef23`, and `__gg__dividef45`.
- `conditional_stash(...)` is the central assignment helper. It writes either `__int128` or `GCOB_FP128` results back through `__gg__int128_to_qualified_field` or `__gg__float128_to_qualified_field`, but when `ON SIZE ERROR` is active it snapshots the destination bytes first and restores them if conversion reports an error.
- Fixed-point intermediates use `int256`, a 256-bit union view over `data[32]`, `i64[4]`, and `i128[2]`. A smaller `int128` union is used for carry/overflow handling during partial products and shifts.
- File-scope intermediates carry phase-split operations across runtime calls: `phase1_result` and `phase1_rdigits` for fixed-point subtotals, `phase1_result_float` for floating-point subtotals, and `multiply_intermediate_*` for deferred multiply/divide work.
- Floating helpers `divide_helper_float`, `multiply_helper_float`, `addition_helper_float`, and `subtraction_helper_float` consolidate IEEE-754 error detection by checking for zero division, `inf`, and `nan`.
- Fixed-point helpers include `multiply_int256_by_int64`, `add_int256_to_int256`, `negate_int256`, `subtract_int256_from_int256`, `scale_int256_by_digits`, `divide_int256_by_int64`, `squeeze_int256`, `get_int256_from_qualified_field`, `multiply_int128_by_int128`, `shift_in_place128`, and `divide_int128_by_int128`.

## Control Flow
- Exponentiation in `__gg__pow` converts operands from qualified fields into `GCOB_FP128`, handles special COBOL cases like `0 ** 0` and `0 ** negative`, delegates to `pow`, inspects `errno` and floating-point exception flags, and conditionally stores the result unless a non-overwriting exponentiation error was raised.
- `__gg__process_compute_error` is the final error dispatcher. It interprets the accumulated bitmask and raises one runtime exception via `exception_raise`, prioritizing divide-by-zero, truncation, exponentiation, overflow, then underflow.
- Addition and subtraction support phase-based execution because some COBOL formats compute an intermediate total first and then either accumulate into or assign into one or more targets. Phase 1 reads source operands into either the fixed or float intermediates; phase 2 merges or stores those intermediates into destinations with rounding and size-error handling.
- Fixed-point phase code always aligns decimal scales before arithmetic. It extracts values with `__gg__binary_value_from_qualified_field`, rescales the lower-precision operand by powers of ten, performs integer math in 256 bits, then calls `squeeze_int256` to trim excess fractional digits and detect overflow before writing back.
- Multiplication has two modes. For float participation it uses `GCOB_FP128` helpers. For fixed-point only it builds a 256-bit product from two signed 128-bit values by splitting them into 64-bit limbs and accumulating partial products.
- Division also bifurcates. Float division uses the shared helper; fixed-point division first scales the dividend to preserve `MAX_FIXED_POINT_DIGITS` decimal places, then either performs a simple 64-bit divisor path or a Knuth Algorithm D style long division path when the divisor spans 128 bits.
- `__gg__dividef45` is the most COBOL-specific path because it computes both quotient and remainder. The remainder is derived from the unrounded quotient representation, not the rounded quotient, matching the file’s commentary about NIST behavior.

## Dependencies
- Field extraction and storage depend on libgcobol conversion APIs such as `__gg__float128_from_qualified_field`, `__gg__binary_value_from_qualified_field`, `__gg__int128_to_qualified_field`, `__gg__float128_to_qualified_field`, and `__gg__power_of_ten`.
- Error and runtime integration come from `ec.h` and `libgcobol.h`, notably `exception_raise`, the `compute_error_*` bit flags, `ON_SIZE_ERROR`, field type tags like `FldFloat` and `FldPointer`, and rounding enums like `truncation_e`.
- Floating-point behavior relies on `<cfenv>`, `<cmath>`, `errno`, and `FP128_FUNC(pow)` from `libgcobol-fp.h`.
- The file uses runtime assertion/debug infrastructure such as `massert`, `assert`, and one compile-time guard `#error MAX_FIXED_POINT_DIGITS needs to be 37`.

## Integration Points
- The parser/runtime contract appears to be generated around these C-linkage functions: arguments are always arrays of `cblc_referlet_t`, counts for A/B/C operand groups, a `cbl_round_t` stream, an `on_error_flag`, and a shared `compute_error` accumulator.
- This file does not decide statement semantics by itself; instead it implements the arithmetic sub-operations that higher-level parser logic sequences. The phase-1/phase-2 split is a strong signal that caller order matters and is encoded outside this file.
- Destination writes are intentionally centralized through `conditional_stash`, so any caller expecting COBOL `ON SIZE ERROR` semantics depends on this helper not being bypassed.
- Pointer arithmetic is a narrow special integration case in `__gg__fixed_phase2_assign_to_c`, which masks the upper 64 bits before storing into a `FldPointer` destination.

## Risks
- The design depends heavily on mutable file-scope intermediates (`phase1_result*`, `multiply_intermediate_*`). That simplifies call sequencing but makes reentrancy and thread safety unlikely.
- `conditional_stash` uses heap allocation for every guarded destination write. High-frequency arithmetic with `ON SIZE ERROR` could pay avoidable allocation overhead.
- The fixed-point division path contains hand-rolled wide-integer algorithms, including Knuth-style quotient correction and manual carry/borrow handling. That code is powerful but fragile under maintenance.
- `squeeze_int256` enforces a hard-coded decimal precision contract through binary constants and the compile-time assumption that `MAX_FIXED_POINT_DIGITS == 37`. Any future precision model change will require coordinated rewrites.
- Floating-point error classification collapses several `pow` failure modes into `compute_error_exp_minus_by_frac`, which is pragmatic but loses precision for diagnostics and edge-case behavior analysis.

## Test and Build Signals
- The file is large, monolithic runtime code with many exported `extern "C"` hooks, which suggests it is compiled directly into the libgcobol runtime rather than unit-tested in isolation.
- Defensive checks exist at several levels: `assert`, `massert`, explicit divide-by-zero guards, `errno` and `fetestexcept` checks, and the compile-time `#error` for unsupported fixed-point precision.
- Comments explicitly reference NIST behavior and COBOL format distinctions, which is a signal that conformance tests likely exist elsewhere even though none are embedded here.
- The include list and symbol usage show this file must build in a GCC/libgcobol environment that supports `__int128`, quad-precision floating support via `GCOB_FP128`, and platform math/fenv APIs.
