# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_04fefb8ca58b_0001: lines 1-2827
- chunk_04c47df05d73_0002: lines 2828-5616
- chunk_eb827b866879_0003: lines 5617-8405
- chunk_50ff9e3fad52_0004: lines 8406-11194
- chunk_794a6ce6300b_0005: lines 11195-13983
- chunk_9369fa39e1bf_0006: lines 13984-16772
- chunk_f585c92aeb3e_0007: lines 16773-19561
- chunk_a3fd4e281645_0008: lines 19562-20664

## Synthesized Findings

### chunk_04fefb8ca58b_0001 lines 1-2827

# Chunk Research: chunk_04fefb8ca58b_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 1-2827

## Scope

This chunk is the opening slice of an ARM-only compiler-rt unit test for the unsigned 64-bit ARM EABI helper `__aeabi_uldivmod`. It contains the lit requirements and run line, includes `int_lib.h` and `<stdio.h>`, enters the `#if __arm__` guarded body, defines the assembly-based test helper, establishes one compile-time integer-width assumption, and begins a very large table of precomputed division cases.

The requested range is not a complete C translation unit. It starts the global `tests[][4]` initializer at line 54 and ends in the middle of that initializer at line 2827. The `main()` loop, the end of the table, and the closing preprocessor conditionals are outside this chunk.

## APIs And Data Defined

- Lit test metadata:
  - `// REQUIRES: arm-target-arch || armv6m-target-arch` restricts the test to ARM-capable test configurations.
  - `// RUN: %clang_builtins %s %librt -o %t && %run %t` compiles this file with compiler-rt builtins and executes the produced binary.
- External builtin declaration:
  - `COMPILER_RT_ABI void /* __value_in_regs */ __aeabi_uldivmod(du_int a, du_int b);`
  - The declaration is intentionally written as `void` because the test calls the helper through inline assembly and reads the ABI return registers directly.
- Test helper:
  - `int test_aeabi_uldivmod(du_int a, du_int b, du_int expected_q, du_int expected_r)` calls `__aeabi_uldivmod`, captures quotient and remainder from ARM registers, prints a diagnostic on mismatch, and returns nonzero on failure.
- Compile-time assumption:
  - `char assumption_1[sizeof(di_int) == 2*sizeof(si_int)] = {0};` requires the `int_lib.h` signed double-integer type to be exactly two signed single-integer words. This supports the `%Q`/`%R` register-half assumptions in the inline assembly.
- Test data:
  - `du_int tests[][4]` starts a table whose rows are `{ dividend, divisor, expected_quotient, expected_remainder }`.
  - Lines 56-2827 contain 2,772 visible rows.
  - Each complete dividend block uses 143 nonzero divisor values. The chunk contains complete blocks for dividends from `0x0000000000000000` through `0x000000010747AE14`, then the first 55 rows for dividend `0x000000017FFFFFFF`.
  - The visible divisor set emphasizes small values, word-boundary values, 32-bit maximum-adjacent values, composed high/low-word values, and 64-bit maximum-adjacent values. Examples include `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`, `0x0000000100000000`, `0x8000000000000000`, and `0xFFFFFFFFFFFFFFFF`.

## Control Flow

The executable control flow visible in this chunk is contained in `test_aeabi_uldivmod`:

1. Local `du_int q, r` variables are declared for the observed quotient and remainder.
2. Inline ARM assembly moves the low and high halves of `a` and `b` into the EABI argument registers.
3. The assembly branches to `__aeabi_uldivmod`.
4. The helper copies return registers back into `q` and `r`.
5. The C code compares the observed results with the expected quotient and remainder.
6. On mismatch, `printf` emits the dividend, divisor, observed quotient, observed remainder, expected quotient, and expected remainder in hexadecimal.
7. The function returns `0` for pass and `1` for failure.

The register moves are conditional on `_YUGA_BIG_ENDIAN`. In little-endian mode the dividend is passed as low half in `r0` and high half in `r1`, while the divisor is passed as low half in `r2` and high half in `r3`; quotient and remainder are read back in the same low/high order from `r0:r1` and `r2:r3`. In big-endian mode the high/low register ordering is reversed for both inputs and outputs.

The table itself has no direct control flow in this chunk. Its rows are consumed by the later `main()` loop outside the requested range.

## State And Data Effects

- The chunk defines global read-only-by-convention test data in `tests`, although it is not declared `const`.
- `test_aeabi_uldivmod` mutates only local variables `q` and `r`.
- The inline assembly clobbers `lr`, `r0`, `r1`, `r2`, and `r3` and calls into the runtime builtin.
- On failure, the helper writes to standard output through `printf`.
- There is no heap allocation, file I/O, persistent state, or mutation of the `tests` table in the visible range.

## Dependencies

- `int_lib.h` supplies compiler-rt integer typedefs such as `du_int`, `di_int`, and `si_int`, plus ABI macros such as `COMPILER_RT_ABI`.
- `<stdio.h>` supplies `printf`.
- The file depends on an ARM compiler accepting GNU-style extended inline assembly, `%Q`/`%R` operand modifiers for integer halves, and ARM register names `r0`-`r3` and `lr`.
- `_YUGA_BIG_ENDIAN` controls register-half ordering for big-endian targets.
- The linked compiler-rt builtins library must provide `__aeabi_uldivmod`.
- The lit substitutions `%clang_builtins`, `%librt`, and `%run` come from the compiler-rt test infrastructure.
- The unshown `main()` below this chunk is required to iterate over `tests` and aggregate failures.

## Risks And Invariants

- The core ABI invariant is that `__aeabi_uldivmod` returns a two-field value-in-registers result: quotient in `r0:r1` and remainder in `r2:r3`, with word order adjusted for endianness. Any mismatch between the assembly and the target ABI will produce false failures.
- The declaration intentionally does not model the returned struct in C. Calling the helper normally or changing the declaration without preserving the register capture would alter the purpose of this test.
- The inline assembly has a narrow target contract. It is guarded by `#if __arm__`; compiling it for non-ARM targets would fail or be meaningless.
- The table avoids division by zero in the visible rows. Introducing a zero divisor would make expected behavior undefined for this runtime helper test.
- Expected values must satisfy unsigned 64-bit division semantics: `dividend == divisor * expected_quotient + expected_remainder` and `expected_remainder < divisor`.
- The global data is large and generated-looking. Manual row edits risk subtle expected-value mistakes that may only fail on specific ARM configurations.
- The range boundary is mid-initializer and mid-dividend block. Chunk-local syntax checks or table completeness checks will fail unless they account for the continuation after line 2827.
- The `printf` format uses `%llX` with `du_int` values. This relies on `du_int` being compatible with `unsigned long long` on the tested compiler-rt configuration.

## Unresolved Cross-Chunk References

- The remainder of `tests[][4]` after line 2827 is outside this chunk, including the rest of the `0x000000017FFFFFFF` dividend block and many later dividend blocks.
- The closing brace and semicolon for `tests`, the `#endif` closing `#if __arm__`, `main()`, and the final non-ARM handling are outside this range.
- The actual implementation of `__aeabi_uldivmod` is linked from compiler-rt builtins and is not visible here.
- The source test named in the comment, `udivmoddi4_test.c`, is outside this chunk; it likely explains the generated-case pattern but is not needed to understand the visible harness.
- The definitions of `du_int`, `di_int`, `si_int`, `COMPILER_RT_ABI`, and `_YUGA_BIG_ENDIAN` are external to this file.


### chunk_04c47df05d73_0002 lines 2828-5616

# Chunk Research: chunk_04c47df05d73_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`  
Line range: 2828-5616

## Scope

This chunk is a contiguous slice of the large `du_int tests[][4]` initializer used by the ARM EABI unsigned 64-bit divide/modulo unit test. It contains 2,789 table rows. Each row has the shape:

`{ dividend, divisor, expected_quotient, expected_remainder }`

There are no function definitions, declarations, preprocessor directives, loops, branches, or local comments inside this line range. The chunk contributes expected-output data consumed by the test harness outside the chunk.

## APIs And Exports

This chunk does not define a standalone API. Its only exported surface is data inside the file-scope `tests` array declared earlier as `du_int tests[][4]`.

The row contract is inherited from the surrounding file:

- Column 0 is the unsigned 64-bit dividend passed as `a`.
- Column 1 is the unsigned 64-bit divisor passed as `b`.
- Column 2 is the expected quotient from `a / b`.
- Column 3 is the expected remainder from `a % b`.

The table values are written as `uLL` hexadecimal constants so they can initialize `du_int` values precisely across 32-bit ARM test builds.

## Data Coverage

The chunk begins in the middle of the dividend group for `0x000000017FFFFFFF` and ends in the middle of the dividend group for `0x0000000300000002`.

Dividend groups visible in this chunk:

- Partial group: `0x000000017FFFFFFF`, from divisor `0x0000001080000000` through `0xFFFFFFFFFFFFFFFF`.
- Full groups: `0x0000000180000000`, `0x00000001FFFFFFFD`, `0x00000001FFFFFFFE`, `0x00000001FFFFFFFF`, `0x0000000200000000`, `0x0000000200000001`, `0x0000000200000002`, `0x0000000200000003`, `0x0000000200000010`, `0x00000002078644FA`, `0x000000020747AE14`, `0x000000027FFFFFFF`, `0x0000000280000000`, `0x00000002FFFFFFFD`, `0x00000002FFFFFFFE`, `0x00000002FFFFFFFF`, `0x0000000300000000`, and `0x0000000300000001`.
- Partial group: `0x0000000300000002`, from divisor `0x0000000000000001` through `0xFFFFFFFE7FFFFFFF`.

The divisors follow the surrounding generated grid of boundary-heavy values: tiny divisors, powers and near-powers of two, 32-bit boundary values, mixed high/low-word constants such as `0x078644FA...` and `0x0747AE14...`, signed-boundary-looking values such as `0x7FFFFFFF...` and `0x80000000...`, and all-ones/near-all-ones high-word cases. The expected results cover both nonzero quotient cases when `dividend >= divisor` and quotient-zero cases when the divisor exceeds the dividend.

## Control Flow

There is no control flow in this chunk. At runtime, rows from this range are reached only by the `main()` loop outside the chunk, which computes `N = sizeof(tests) / sizeof(tests[0])` and calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])` for every row.

The only effective ordering is data ordering. The file relies on the rows being inside the `tests` initializer and separated by commas. No row in this chunk names another row, and no row changes test behavior except by adding one more case to the global table.

## State And Dependencies

State represented here is expected arithmetic truth data for the `__aeabi_uldivmod` test. The chunk depends on context outside the range for:

- The `du_int` type from `int_lib.h`.
- The `tests[][4]` declaration opened before line 2828.
- The `#if __arm__` conditional that includes this data only for ARM builds.
- The `test_aeabi_uldivmod` helper that performs inline-assembly calls to `__aeabi_uldivmod` and compares the returned quotient and remainder.
- The `main()` loop near the end of the file that iterates through every row.

The data has no mutable state. The test executable reads the rows and returns failure when any actual quotient/remainder pair differs from the expected pair.

## Risks And Fragility

- The chunk is generated-looking, dense, and repetitive. A single wrong literal can create a false failure or hide a real ABI/runtime divide bug.
- Because this range starts and ends mid-table, syntax depends on neighboring chunks preserving commas, braces, the opening `tests` declaration, and the final array terminator.
- Values around `0x00000001FFFFFFFF`, `0x0000000200000000`, `0x00000002FFFFFFFF`, and `0x0000000300000000` are important 32-bit word-boundary cases for a 64-bit division routine on 32-bit ARM. Off-by-one mistakes in expected quotient/remainder literals are especially plausible here.
- Many rows intentionally have quotient `0` and remainder equal to the dividend because the divisor is larger than the dividend. Mechanical edits that normalize or compress these rows could accidentally remove useful divisor-boundary coverage.
- The divisor list includes no zero divisor in this chunk; adding one would introduce undefined/trapping divide behavior rather than another ordinary expected-output case.
- The harness uses ARM register-return ABI details outside this chunk. These table rows cannot validate the ABI path unless the surrounding inline assembly and `__aeabi_uldivmod` declaration remain correct.

## Unresolved Cross-Chunk References

- The chunk starts at line 2828 after earlier rows for the same dividend `0x000000017FFFFFFF`; the beginning of that dividend's divisor sweep is in the previous chunk.
- The chunk ends at line 5616 before the remaining divisors for dividend `0x0000000300000002`; subsequent rows are in the next chunk.
- The declaration of `tests`, the meaning of each column, and the `__arm__` guard are outside this line range.
- The execution path through `main()` and `test_aeabi_uldivmod()` is outside this chunk and must be covered by neighboring chunk reports or the final per-file merge.
- The source comments say the test is based on `udivmoddi4_test.c`, but the corresponding generator or source table is not visible in this chunk.


### chunk_eb827b866879_0003 lines 5617-8405

# Chunk Research: chunk_eb827b866879_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 5617-8405

## Scope

This chunk is a middle slice of the `tests[][4]` initializer for the ARM EABI unsigned 64-bit division/modulo test. It contains 2,789 table rows. Each row has the shape:

`{ dividend, divisor, expected_quotient, expected_remainder }`

The chunk does not define functions, macros, or types. Its behavior is data-driven through the surrounding file's ARM-only test harness.

## APIs And Data Contract

The visible API contract is the table row format consumed elsewhere by `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.

The chunk contributes constants to the global `du_int tests[][4]` array declared before this range. The first two fields are operands passed to `__aeabi_uldivmod`; the last two fields are the expected unsigned quotient and remainder. All literals are 64-bit unsigned constants using the `uLL` suffix.

No divisor-zero case is visible in this chunk. The first complete divisor subgrid starts at divisor `0x0000000000000001uLL`, preserving the division precondition.

## Operand Coverage

The chunk starts partway through the dividend block for `0x0000000300000002uLL`, covering only the final 16 high-end divisors from `0xFFFFFFFE80000000uLL` through `0xFFFFFFFFFFFFFFFFuLL`. Those entries all expect quotient zero and remainder equal to the dividend because every visible divisor is larger than the dividend.

It then contains full 143-row divisor sweeps for these dividends:

- `0x0000000300000003uLL`
- `0x0000000300000010uLL`
- `0x00000003078644FAuLL`
- `0x000000030747AE14uLL`
- `0x000000037FFFFFFFuLL`
- `0x0000000380000000uLL`
- `0x00000003FFFFFFFDuLL`
- `0x00000003FFFFFFFEuLL`
- `0x00000003FFFFFFFFuLL`
- `0x0000001000000000uLL`
- `0x0000001000000001uLL`
- `0x0000001000000002uLL`
- `0x0000001000000003uLL`
- `0x0000001000000010uLL`
- `0x00000010078644FAuLL`
- `0x000000100747AE14uLL`
- `0x000000107FFFFFFFuLL`
- `0x0000001080000000uLL`
- `0x00000010FFFFFFFDuLL`

For each full sweep, the divisor grid uses representative low/high 32-bit boundary values. The zero high word uses nonzero low words only: `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`. Nonzero high words use the same low-word set plus low zero, across high words such as `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`.

The chunk ends partway through the next dividend block, `0x00000010FFFFFFFEuLL`, covering the first 56 divisor cases from `0x0000000000000001uLL` through `0x0000001080000000uLL`.

## Control Flow

There is no local control flow in this slice. At runtime, the surrounding `main()` loop iterates over `tests`, calls the helper once per row, and fails immediately if a row produces a mismatched quotient or remainder.

Within this chunk, the effective flow is table order. The ordering groups rows by fixed dividend, then walks the divisor grid. This matters for diagnostics because the harness prints the failing operand pair, but does not print the table index.

## State

The only state contributed by this chunk is immutable test data in the `tests` global array. There are no mutable globals, local variables, heap allocations, or side effects here.

The expected values encode the invariant `dividend == divisor * expected_quotient + expected_remainder` with `expected_remainder < divisor`. Rows where the divisor exceeds the dividend consistently expect quotient `0` and remainder equal to the dividend.

## Dependencies

This data depends on declarations outside the chunk:

- `du_int` from `int_lib.h`.
- The `tests[][4]` declaration and surrounding braces.
- The ARM-only `#if __arm__` region.
- `test_aeabi_uldivmod`, which performs the inline assembly call to `__aeabi_uldivmod`.
- The file-level `main()` loop that consumes every row.

The expected results depend on standard unsigned 64-bit division semantics and on the ARM EABI helper returning quotient and remainder correctly through the value-in-registers convention handled by the surrounding helper.

## Risks

The largest local risk is transcription or generation drift in the table. Since the file is a large static initializer, a single wrong expected quotient or remainder will only be caught by running the test on an ARM target.

Chunk boundaries split logical dividend groups. This chunk begins in the final portion of the `0x0000000300000002uLL` sweep and ends before completing the `0x00000010FFFFFFFEuLL` sweep. Any merged report should avoid treating this chunk as a complete table section on its own.

The divisor grid is patterned but not programmatically generated in this file. Future edits could introduce missing, duplicated, or reordered cases without compiler diagnostics, as long as the initializer syntax remains valid.

## Unresolved Cross-Chunk References

The beginning of the `0x0000000300000002uLL` dividend sweep is in the previous chunk. The remainder of the `0x00000010FFFFFFFEuLL` dividend sweep is in the next chunk.

The array declaration, helper function, ABI comments, and `__aeabi_uldivmod` call mechanics are outside this line range. The closing array brace and `main()` loop are also outside this chunk. A final per-file report should merge those control-flow and ABI details with this chunk's table coverage.


### chunk_50ff9e3fad52_0004 lines 8406-11194

# Chunk Research: chunk_50ff9e3fad52_0004

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 8406-11194

## Scope

This chunk is a middle slice of the generated `du_int tests[][4]` initializer used by the ARM `__aeabi_uldivmod` unit test. It contains only table rows, each shaped as `{ dividend, divisor, expected_quotient, expected_remainder }`, with all values expressed as unsigned 64-bit hexadecimal literals.

The range begins in the final divisor cases for dividend `0x00000010FFFFFFFEuLL`, then covers complete divisor sweeps for dividends from `0x00000010FFFFFFFFuLL` through `0x0747AE1400000010uLL`, and ends partway through the sweep for dividend `0x0747AE14078644FAuLL`.

## APIs And Data

- No functions, types, macros, or externally callable APIs are defined in this chunk.
- The data contributes rows to the file-scope `du_int tests[][4]` array declared earlier in the file.
- There are 2,789 visible test rows in this range.
- The first column is grouped by dividend. Visible dividend groups are:
  - `0x00000010FFFFFFFEuLL`: tail only, 87 rows at lines 8406-8492.
  - `0x00000010FFFFFFFFuLL`: full 143-row divisor sweep at lines 8493-8635.
  - `0x078644FA00000000uLL` through `0x078644FAFFFFFFFFuLL`: eleven full 143-row sweeps at lines 8636-10351.
  - `0x0747AE1400000000uLL` through `0x0747AE1400000010uLL`: five full 143-row sweeps at lines 10352-11066.
  - `0x0747AE14078644FAuLL`: first 128 rows of a sweep at lines 11067-11194.
- The divisor set is the same generated boundary set used throughout the array. In complete groups it has 143 nonzero divisors, including small divisors (`1`, `2`, `3`, `0x10`), 32-bit boundary values (`0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD` through `0xFFFFFFFF`), low/high word combinations around `0x00000001`, `0x00000002`, `0x00000003`, `0x00000010`, generated constants `0x078644FA` and `0x0747AE14`, and high 64-bit boundary combinations up to `0xFFFFFFFFFFFFFFFF`.
- Rows where `divisor > dividend` deliberately expect quotient `0` and remainder equal to the dividend.
- Rows where `divisor == dividend` expect quotient `1` and remainder `0`; examples visible include `0x00000010FFFFFFFE / 0x00000010FFFFFFFE`, `0x0747AE1400000000 / 0x0747AE1400000000`, and `0x0747AE14078644FA / 0x0747AE14078644FA`.

## Control Flow

There is no local control flow in this chunk. Control flow is supplied later by `main`, which iterates over every row of `tests` and calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.

At runtime on ARM targets, each row drives one call to `__aeabi_uldivmod` through the inline-assembly wrapper defined earlier in the file. A mismatch between returned quotient/remainder and columns three/four causes diagnostic output and makes the test fail with return value `1`.

## State And Data Effects

- The chunk initializes static test data only; it performs no reads, writes, allocation, I/O, or mutation by itself.
- The rows become part of the compiled binary's constant/static data for the test executable.
- Runtime state affected indirectly is limited to loop progress in `main`, local quotient/remainder temporaries in `test_aeabi_uldivmod`, and possible `printf` output on failures.
- The table intentionally stresses unsigned 64-bit division around carry/borrow-sensitive boundaries: low-word all-ones transitions, `0x7FFFFFFF`/`0x80000000`, near-`UINT32_MAX`, and high-word constants such as `0x078644FA` and `0x0747AE14`.

## Dependencies

- Depends on `du_int`, `di_int`, and `si_int` from `int_lib.h`.
- Depends on the surrounding declaration and initialization of `du_int tests[][4]`, which starts before this chunk and ends after it.
- Depends on the earlier `test_aeabi_uldivmod` helper to interpret each row as dividend, divisor, expected quotient, and expected remainder.
- Depends on the compiler-rt ARM EABI function `__aeabi_uldivmod` supplied by `%librt` in the test RUN line.
- Depends on ARM-target compilation for execution of the real test path. Non-ARM builds skip the table-driven test in `main`.

## Risks And Invariants

- Every row must satisfy unsigned arithmetic identity: `dividend == divisor * expected_quotient + expected_remainder`, with `expected_remainder < divisor`.
- Divisors are nonzero in this chunk; adding a zero divisor would introduce undefined or target-specific behavior for the runtime helper.
- The four-column order is an implicit contract with `main` and `test_aeabi_uldivmod`. Swapping quotient/remainder or dividend/divisor would compile but invalidate the test.
- The generated ordering is part of the intended coverage pattern. Removing a divisor row from one dividend group reduces systematic boundary coverage and may be hard to notice in such a large initializer.
- This chunk starts and ends inside larger dividend sweeps, so chunk-local row counts are incomplete for the first and last visible dividends.
- Since literals use the `uLL` suffix, changing suffixes or narrowing values could alter type checking or constant interpretation on some test hosts.

## Unresolved Cross-Chunk References

- Lines before 8406 contain the beginning of the `tests` array and the earlier rows for dividend `0x00000010FFFFFFFEuLL`; this chunk only sees its final 87 divisor cases.
- Lines after 11194 contain the remaining divisor cases for dividend `0x0747AE14078644FAuLL` and all later dividend groups through the end of the array.
- The executable loop and ARM/non-ARM conditional behavior are defined after the array, outside this chunk.
- The inline-assembly calling convention details for `__aeabi_uldivmod`, including endian-specific register moves, are defined before the table and are not repeated here.
- The method or generator that produced the exhaustive operand grid is not visible in this chunk.


### chunk_794a6ce6300b_0005 lines 11195-13983

# Chunk Research: chunk_794a6ce6300b_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 11195-13983

## Scope

This chunk is a data-only slice of the `du_int tests[][4]` initializer used by the ARM `__aeabi_uldivmod` unit test. Each row has the shape `{ dividend, divisor, expected_quotient, expected_remainder }` and supplies one unsigned 64-bit division case to the file-level test loop.

The range contains 2,789 table rows. It starts in the final high-divisor tail of the dividend `0x0747AE14078644FA`, then includes complete divisor sweeps for dividends from `0x0747AE140747AE14` through `0x8000000000000000`, and ends partway through the divisor sweep for dividend `0x8000000000000001`.

The visible complete dividend groups each use the same 143-value divisor set seen elsewhere in the generated table. The divisor set mixes small values (`1`, `2`, `3`, `0x10`), 32-bit boundary values (`0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`), nearby 64-bit carry-boundary values (`0x0000000100000000` and neighbors), pattern constants involving `0x0747AE14` and `0x078644FA`, signed-boundary-looking unsigned values around `0x7FFFFFFFFFFFFFFF` and `0x8000000000000000`, and high all-ones-adjacent divisors.

## APIs And Data Defined

- This chunk defines no functions, structs, macros, typedefs, or declarations.
- Its only API contribution is static test data in the file-scope `du_int tests[][4]` array declared earlier in the file.
- Each row contributes inputs and expected outputs for `test_aeabi_uldivmod(a, b, expected_q, expected_r)`, which later calls the runtime symbol `__aeabi_uldivmod`.
- The first column is the dividend. Visible dividend group starts are:
  `0x0747AE14078644FA` tail only,
  `0x0747AE140747AE14`,
  `0x0747AE147FFFFFFF`,
  `0x0747AE1480000000`,
  `0x0747AE14FFFFFFFD`,
  `0x0747AE14FFFFFFFE`,
  `0x0747AE14FFFFFFFF`,
  `0x7FFFFFFF00000000`,
  `0x7FFFFFFF00000001`,
  `0x7FFFFFFF00000002`,
  `0x7FFFFFFF00000003`,
  `0x7FFFFFFF00000010`,
  `0x7FFFFFFF078644FA`,
  `0x7FFFFFFF0747AE14`,
  `0x7FFFFFFF7FFFFFFF`,
  `0x7FFFFFFF80000000`,
  `0x7FFFFFFFFFFFFFFD`,
  `0x7FFFFFFFFFFFFFFE`,
  `0x7FFFFFFFFFFFFFFF`,
  `0x8000000000000000`,
  and partial coverage for `0x8000000000000001`.
- Expected quotients and remainders exercise both trivial and non-trivial cases: zero quotient when divisor exceeds dividend, exact division with zero remainder, quotient one near equality, and large quotients for small divisors.

## Control Flow

There is no executable control flow inside this chunk. Control flow is inherited from the surrounding file:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])` on ARM targets.
2. It iterates over every row in `tests`.
3. For each row, it calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. `test_aeabi_uldivmod` prepares ARM argument registers, branches to `__aeabi_uldivmod`, collects quotient and remainder from registers, compares them with this table's expected values, and returns nonzero on mismatch.
5. `main()` returns `1` on the first failing row; otherwise it returns `0`.

This chunk therefore affects runtime behavior only by adding rows to the iteration. A wrong expected value or malformed row would make the test fail even if the implementation is correct, while a missing row would reduce coverage for the corresponding operand pair.

## State And Data Effects

- The chunk creates compile-time initialized read-only-style test data; it performs no reads, writes, allocations, or I/O itself.
- Runtime state affected indirectly includes the local loop index in `main`, the local `q` and `r` variables in `test_aeabi_uldivmod`, and ARM call-clobbered registers used by the inline assembly harness.
- The rows intentionally cover unsigned division around 31-bit, 32-bit, 63-bit, and 64-bit boundary regions. Dividends near `0x7FFFFFFFFFFFFFFF` and `0x8000000000000000` are especially relevant to algorithms that split operands into high and low 32-bit halves.
- Divisors are never zero in this visible range. The file avoids relying on undefined or ABI-specific divide-by-zero behavior for these rows.
- Many rows have quotient `0` and remainder equal to the dividend, which validates the `divisor > dividend` path. Other rows have exact or near-exact quotients that validate remainder reconstruction.

## Dependencies

- The table element type `du_int` comes from `int_lib.h`, included near the top of the file.
- The surrounding declaration `du_int tests[][4]` and the enclosing `#if __arm__` block are outside this chunk but required for these rows to compile.
- `main()` and `test_aeabi_uldivmod` outside this chunk define how the four columns are interpreted.
- The test depends on the compiler-rt builtin symbol `__aeabi_uldivmod`, linked through the `%clang_builtins %s %librt` lit command at the top of the file.
- The inline assembly harness depends on ARM register conventions and on `_YUGA_BIG_ENDIAN` to select the correct word order for 64-bit values.
- The test is only meaningful on targets satisfying the lit requirement `arm-target-arch || armv6m-target-arch`; non-ARM compilation prints `skipped` and does not consume this table.

## Risks And Invariants

- Row ordering is not semantically required by `main()`, but the generated sweep pattern makes omissions and duplicate operand pairs easier to detect. Manual edits that disturb the pattern can hide coverage gaps.
- Every row must contain exactly four `du_int` constants in the expected column order: dividend, divisor, quotient, remainder. Swapping quotient and remainder would compile but fail at runtime.
- All constants use the `uLL` suffix. Removing it could change literal typing on some hosts or introduce warnings/errors in this compiler-rt test environment.
- Expected values must satisfy `dividend == divisor * expected_quotient + expected_remainder` and `expected_remainder < divisor` under unsigned 64-bit arithmetic. These are table invariants, not checked until the external builtin is executed.
- Boundary rows around `0x7FFFFFFFFFFFFFFF`, `0x8000000000000000`, `0xFFFFFFFF00000000`, and adjacent values are high-value coverage for carry, normalization, and high-word comparison bugs in 64-bit unsigned division.
- Because this chunk starts and ends inside the array initializer, it is not syntactically standalone. Chunk-local tooling must include neighboring lines to see the declaration, opening brace, closing brace, and conditional compilation structure.

## Unresolved Cross-Chunk References

- Lines before 11195 contain the start of `tests[][4]`, earlier dividend groups, and the first part of the `0x0747AE14078644FA` divisor sweep. This chunk begins with only that dividend's final 15 high-divisor rows.
- Lines after 13983 contain the remaining divisor rows for dividend `0x8000000000000001` and all later dividend groups through the end of the table.
- The function declaration and inline assembly implementation of `test_aeabi_uldivmod` are outside this chunk, so register-level ABI handling must be reviewed in earlier lines.
- The `main()` loop that consumes this table is outside this chunk near the end of the file.
- The actual `__aeabi_uldivmod` implementation is external to this test source, in compiler-rt runtime code selected by the build and target configuration.


### chunk_9369fa39e1bf_0006 lines 13984-16772

# Chunk Research: chunk_9369fa39e1bf_0006

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 13984-16772

## Scope

This chunk is a middle slice of the `du_int tests[][4]` initializer used by the ARM EABI unsigned 64-bit division/modulo unit test. It contains 2,789 table rows. Each row has four unsigned 64-bit constants:

1. dividend `a`
2. divisor `b`
3. expected quotient
4. expected remainder

The requested range starts in the middle of the dividend group for `0x8000000000000001uLL` and ends in the middle of the dividend group for `0xFFFFFFFD80000000uLL`, so it is not a standalone logical block. It covers 20 visible dividend values and 143 visible divisor values, with the first and last dividend groups truncated by chunk boundaries.

## APIs And Data Defined

- No new C functions, macros, types, or external APIs are defined in this chunk.
- The chunk contributes data to the file-scope `du_int tests[][4]` array declared earlier in the same file.
- The data is compiled only under `#if __arm__`; non-ARM builds skip the table and print `skipped` from `main`.
- Each row is a test vector for `test_aeabi_uldivmod(a, b, expected_q, expected_r)`, which calls the runtime helper `__aeabi_uldivmod`.
- The visible dividends are:
  - `0x8000000000000001uLL`: lines 13984-14069, 86 visible rows, continuation from the previous chunk.
  - `0x8000000000000002uLL` through `0x80000000FFFFFFFFuLL`: ten complete 143-row groups.
  - `0xFFFFFFFD00000000uLL` through `0xFFFFFFFD7FFFFFFFuLL`: eight complete 143-row groups.
  - `0xFFFFFFFD80000000uLL`: lines 16644-16772, 129 visible rows, continuing into the next chunk.
- The divisor grid combines small constants, 32-bit boundary-adjacent constants, mixed high/low 32-bit patterns, and near-maximum unsigned values. Visible examples include `1`, `2`, `3`, `0x10`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`, `0x100000000`, `0x078644FA...`, `0x0747AE14...`, `0x7FFFFFFF...`, `0x80000000...`, `0xFFFFFFFD...`, and `0xFFFFFFFF...`.

## Control Flow

There is no local executable control flow in this chunk. It is a flat initializer consumed by the shared test harness.

At runtime, control flow is supplied by code outside the chunk:

1. `main` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. `main` iterates all rows in source order.
3. For each row, it calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. `test_aeabi_uldivmod` uses inline ARM assembly to place the dividend and divisor into the AAPCS return/input registers, calls `__aeabi_uldivmod`, extracts quotient and remainder from registers, compares against the row's expected values, and prints an error on mismatch.
5. The first failing vector returns nonzero from `main`; otherwise the test exits with `0`.

This chunk therefore affects control flow only indirectly: an incorrect expected quotient/remainder can cause an early test failure when its row is reached.

## State And Data Effects

- The chunk initializes static test data. It does not mutate state, allocate memory, perform I/O, or call functions.
- Each row encodes the invariant `a == b * expected_q + expected_r` with `expected_r < b` for unsigned 64-bit arithmetic.
- Several rows intentionally exercise quotient collapse to zero when `b > a`; in those cases the expected remainder equals the dividend.
- Rows around equal or near-equal operands exercise transitions where the quotient changes between `1` and `0`, for example dividend `0x8000000000000001uLL` divided by `0x8000000000000001uLL` versus larger divisors.
- Rows with divisors near 32-bit and 64-bit boundaries stress carry, borrow, normalization, and high-word/low-word handling in the implementation under test.
- The visible data continues the file's generated Cartesian-style coverage pattern: fixed dividend groups paired with a repeated divisor set and precalculated expected quotient/remainder pairs.

## Dependencies

- `du_int`, `di_int`, `si_int`, `COMPILER_RT_ABI`, and `_YUGA_BIG_ENDIAN` come from `int_lib.h` and compiler-rt support headers outside this chunk.
- The tested symbol is `__aeabi_uldivmod`, declared near the top of the file and supplied by compiler-rt's ARM builtins library at link time.
- The caller-side ABI details are implemented in `test_aeabi_uldivmod`, outside this chunk. That code depends on ARM inline assembly constraints, `%Q`/`%R` 64-bit operand halves, and endian-specific register ordering.
- The enclosing `#if __arm__` guard and `main` loop are outside the chunk but determine whether this data is compiled and how it is consumed.
- Neighboring chunks hold earlier and later portions of the same `tests` initializer. Complete validation of group regularity requires those adjacent rows.

## Risks And Invariants

- The main risk in this chunk is data fidelity. A single wrong constant will compile cleanly but report a false runtime failure or, worse, miss a real `__aeabi_uldivmod` defect if the expected value matches a buggy implementation.
- Because rows are positional arrays rather than named fields, column order is an important invariant: dividend, divisor, quotient, remainder. Swapping quotient and remainder would not be caught by the compiler.
- Divisors must remain nonzero. Division by zero would make the runtime helper behavior outside the intended test contract.
- The first and last visible groups are partial due to chunk boundaries. Missing rows at those edges are not defects in this chunk by themselves.
- Hex literals use `uLL` suffixes to force unsigned 64-bit constants. Removing suffixes could change typing diagnostics or constant interpretation on some targets.
- The table is enormous and manually unreadable; review should rely on generation scripts, independent arithmetic checks, or comparison against the upstream compiler-rt test rather than spot inspection alone.
- The harness stops on the first mismatch, so an early bad row in this chunk can prevent later rows in the same chunk or later chunks from being exercised in a single run.

## Unresolved Cross-Chunk References

- Lines before 13984 contain the beginning of the `0x8000000000000001uLL` dividend group and the earlier dividend groups in the same `tests` array.
- Lines after 16772 contain the remainder of the `0xFFFFFFFD80000000uLL` dividend group and subsequent dividend groups up to the end of the table.
- The declaration of `tests`, the `#if __arm__` guard, the `test_aeabi_uldivmod` helper, and the `__aeabi_uldivmod` declaration are outside this chunk.
- The `main` loop that consumes the array is outside this chunk at the end of the file.
- The source or script that generated these expected quotient/remainder values is not visible in this chunk.


### chunk_f585c92aeb3e_0007 lines 16773-19561

# Chunk Research: chunk_f585c92aeb3e_0007

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`  
Line range: 16773-19561

## Scope

This chunk is a contiguous slice of the static `du_int tests[][4]` initializer used by the ARM EABI unsigned 64-bit divide/modulo unit test. It contains only table rows; there are no function definitions, declarations, preprocessor directives, loops, branches, or local variables in this range.

Each row has the form:

```c
{ dividend, divisor, expected_quotient, expected_remainder },
```

The visible 2,789 rows cover high unsigned 64-bit dividend values near the top of the range. The chunk starts at the tail of the dividend group `0xFFFFFFFD80000000`, covers complete groups from `0xFFFFFFFDFFFFFFFD` through `0xFFFFFFFF00000003`, and ends partway through the group for `0xFFFFFFFF00000010`.

## APIs

This chunk does not define a callable API. Its effective API surface is data consumed by the surrounding test harness:

- `tests[][4]`: a global array of `du_int` quadruples declared earlier in the file.
- Column 0 is the dividend passed as the first argument to `test_aeabi_uldivmod`.
- Column 1 is the nonzero divisor passed as the second argument.
- Column 2 is the expected unsigned 64-bit quotient.
- Column 3 is the expected unsigned 64-bit remainder.

The surrounding file's runtime API under test is `__aeabi_uldivmod(du_int a, du_int b)`, but this chunk only supplies inputs and expected outputs for that ABI helper.

## Control Flow

There is no local control flow in this line range. Runtime flow is external:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. It iterates all rows of `tests`.
3. For each row, it calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. The helper invokes `__aeabi_uldivmod` with inline ARM assembly, compares returned quotient/remainder with the row's expected values, prints a diagnostic on mismatch, and returns failure to `main()`.

Rows in this chunk are therefore executed only as part of the whole `tests` array traversal. Their position matters for coverage continuity but not for branching inside the chunk.

## State

The only state contributed by this chunk is immutable test-vector data compiled into the `tests` array when `__arm__` is enabled. It does not allocate memory, mutate globals, take locks, or perform I/O.

The values exercise unsigned division behavior around high 64-bit boundaries:

- Tail of `0xFFFFFFFD80000000` divided by very large divisors, where expected quotient is zero and remainder equals the dividend because the divisor is larger.
- Full dividend groups for values such as `0xFFFFFFFDFFFFFFFD`, `0xFFFFFFFE00000000`, `0xFFFFFFFE80000000`, `0xFFFFFFFEFFFFFFFF`, and `0xFFFFFFFF00000003`.
- Partial group for `0xFFFFFFFF00000010`, ending at divisor `0x00000010FFFFFFFE`.

The divisor set is the same generated boundary/value grid used elsewhere in the file: small constants, 32-bit edge values, mixed high/low 32-bit patterns, powers and near-powers around `0x80000000`, and near-maximum 64-bit values. Because the requested range starts and ends mid-grid, the first dividend has only 14 visible divisor rows and the last dividend has only 58 visible divisor rows; complete visible dividend groups have 143 rows each.

## Dependencies

Direct dependencies visible from the surrounding file are:

- `du_int`, `di_int`, and `si_int` from `int_lib.h`.
- The compiler-rt ARM builtins test infrastructure via `%clang_builtins`, `%librt`, and `%run` in the file-level RUN line.
- The `__arm__` preprocessor guard; the `tests` array and the tested helper path are only compiled for ARM targets.
- The external compiler-rt implementation of `__aeabi_uldivmod`.
- The surrounding `test_aeabi_uldivmod` function, which relies on ARM register conventions and `_YUGA_BIG_ENDIAN` handling for returned quotient and remainder.

This chunk also depends on adjacent portions of the same initializer for syntactic completeness: the opening declaration and `{` are before this range, and the closing `};` is after this range.

## Risks And Edge Cases

- Boundary incompleteness: the chunk begins after the `0xFFFFFFFD80000000` dividend group has already started and ends before the `0xFFFFFFFF00000010` group is complete. A per-chunk consumer must not infer that these groups have only the visible rows.
- Table correctness is all-or-nothing at runtime. A single incorrect literal in any of the four columns can cause the whole ARM test executable to return failure.
- The data is highly repetitive and generated-looking. Manual edits are prone to transposition errors between divisor, quotient, and remainder columns, especially around values that differ by one bit or one low word.
- All divisors in this chunk are nonzero. Division-by-zero behavior is not covered here and should not be inferred from this slice.
- The expected values rely on unsigned 64-bit arithmetic. Treating the `0xFFFF...` dividends as signed negative values would produce a different interpretation, but the `uLL` suffix and `du_int` type keep the intended unsigned semantics.
- Several expected quotient/remainder pairs test cases where quotient is zero, one, two, or a small value for large divisors. These are important for catching comparison, normalization, and high-word handling bugs in `__aeabi_uldivmod`.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of the `0xFFFFFFFD80000000` dividend group and all earlier rows of the same `tests` initializer.
- Next chunk: continues the `0xFFFFFFFF00000010` dividend group starting after divisor `0x00000010FFFFFFFE`, then continues later high-dividend groups.
- Earlier whole-file context: defines the ARM-only test harness, `test_aeabi_uldivmod`, the inline assembly ABI call sequence, and the `tests[][4]` declaration.
- Later whole-file context: closes the `tests` array and defines `main()`'s iteration over every row.
- External implementation context: the actual `__aeabi_uldivmod` algorithm is outside this test file, so this chunk can identify expected behavior but not the implementation path being exercised for each vector.


### chunk_a3fd4e281645_0008 lines 19562-20664

# Chunk Research: chunk_a3fd4e281645_0008

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 19562-20664

## Scope

This chunk is the final slice of `aeabi_uldivmod_test.c`. It begins in the middle of the large `tests` initializer, continues through the last table rows, closes the ARM-only test-data block, and contains the complete `main()` test driver.

## APIs and Entry Points

- `int main()` is defined at lines 20651-20664.
- On ARM builds, `main()` computes `N = sizeof(tests) / sizeof(tests[0])`, iterates every test vector, and calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
- On non-ARM builds, `main()` prints `skipped` and returns success.
- The chunk does not define `test_aeabi_uldivmod`, `tests`, or the integer typedefs used by the test vectors; those are earlier in the same file.

## Test Data

- Lines 19562-20647 are the tail of the `du_int tests[][4]` initializer.
- Each visible row has four unsigned 64-bit literals with `uLL` suffixes. From the visible `main()` call shape and earlier declaration context, the columns are dividend, divisor, expected quotient, and expected remainder.
- The table tail concentrates on high unsigned dividend values:
  - It starts with rows for dividend `0xFFFFFFFF00000010`.
  - It then covers dividends such as `0xFFFFFFFF078644FA`, `0xFFFFFFFF0747AE14`, `0xFFFFFFFF7FFFFFFF`, `0xFFFFFFFF80000000`, `0xFFFFFFFFFFFFFFFD`, `0xFFFFFFFFFFFFFFFE`, and `0xFFFFFFFFFFFFFFFF`.
  - Divisors include small constants, 32-bit boundary values, mixed high/low word values, and all-ones boundary cases.
- The final row at line 20647 validates `0xFFFFFFFFFFFFFFFF / 0xFFFFFFFFFFFFFFFF`, expecting quotient `1` and remainder `0`.

## Control Flow

- Lines 19562-20648 are declarative data only; there is no executable control flow inside the table tail.
- Line 20649 closes the `#if __arm__` region that began before this chunk, so the entire visible table tail is compiled only for ARM.
- In `main()`:
  - The ARM path loops from `i = 0` to `i < N`.
  - Each row is passed to `test_aeabi_uldivmod`.
  - The first failing vector causes immediate process failure with `return 1`.
  - If all vectors pass, execution falls through to `return 0`.
  - The non-ARM path reports `skipped` and returns `0`.

## State

- The chunk contributes immutable static test-vector state through the tail of `tests`.
- Runtime state in this chunk is limited to local variables in `main()`:
  - `N`, the computed number of rows in the full `tests` table.
  - `i`, the current test-vector index.
- No global mutable state is introduced in this chunk.
- The success/failure state is encoded in `main()`'s return value: `0` for pass or skipped, `1` for the first failed ARM vector.

## Dependencies

- `tests` must be declared before this chunk as a four-column array compatible with `sizeof(tests[0])` and `tests[i][0..3]`.
- `test_aeabi_uldivmod` must be declared before `main()` and return nonzero on failure.
- `printf` must be available for the non-ARM skip path.
- The ARM path depends on the surrounding file's `#if __arm__` definitions and on compiler-rt's ARM EABI unsigned 64-bit divide/mod implementation under test.
- The `uLL` literals assume a compiler where unsigned long long can represent the 64-bit constants.

## Risks

- The table is manually expanded and very large. A single incorrect expected quotient or remainder in this tail would produce a false test failure or, worse, miss an arithmetic edge-case regression.
- Because `main()` stops at the first failure, later rows in this chunk are not exercised after an earlier failure. That is useful for fast failure but limits same-run visibility into multiple bad cases.
- The non-ARM path always returns success after printing `skipped`, so build configurations that unexpectedly miss `__arm__` will not validate the table or `__aeabi_uldivmod`.
- The chunk starts mid-initializer. A syntax error or missing comma immediately before line 19562 would affect this chunk, but cannot be fully assessed from this slice alone.
- The table relies on exact unsigned 64-bit arithmetic semantics. Any generator or future edit that accidentally treats literals as signed or truncates them would invalidate boundary rows near `0xFFFFFFFFFFFFFFFF`.

## Unresolved Cross-Chunk References

- The start of `du_int tests[][4]` is outside this chunk, so the chunk depends on earlier lines for the table declaration, opening brace, and column contract.
- `test_aeabi_uldivmod` is called in this chunk but defined earlier. Its inline assembly, endianness handling, and comparison behavior must be researched in an earlier chunk.
- The file-level `#include` directives and typedefs such as `du_int` are outside this chunk.
- The opening `#if __arm__` is outside this chunk; this chunk only shows its closing `#endif` at line 20649 and the separate `main()`-local conditional at lines 20653-20661.

