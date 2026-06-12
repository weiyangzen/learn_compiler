# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2369ed011884_0001: lines 1-2807
- chunk_50ec4439045a_0002: lines 2808-5596
- chunk_c568fc2c4f1f_0003: lines 5597-8385
- chunk_f0f4c86e57cb_0004: lines 8386-11174
- chunk_7ba67f4150c4_0005: lines 11175-13963
- chunk_335903bd949a_0006: lines 13964-16752
- chunk_57bedd547572_0007: lines 16753-19541
- chunk_7dfe800db349_0008: lines 19542-20629

## Synthesized Findings

### chunk_2369ed011884_0001 lines 1-2807

# Chunk Research: chunk_2369ed011884_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`  
Line range: 1-2807

## Scope

This chunk contains the beginning of a compiler-rt builtins unit test for `__udivmoddi4`, the helper used to validate one division/remainder case, a compile-time integer-width assumption, and the first portion of a large static test vector table. The chunk starts the `tests[][4]` initializer but does not close it and does not include `main`.

## APIs And Entry Points

- LLVM lit directives at lines 1-2 compile the file with `%clang_builtins`, link `%librt`, run the resulting executable, and require `librt_has_udivmoddi4`. This ties the test to compiler-rt's test harness and target feature detection.
- Includes:
  - `int_lib.h` supplies compiler-rt integer typedefs such as `du_int`, `di_int`, `si_int`, and the `COMPILER_RT_ABI` calling/visibility macro.
  - `<stdio.h>` supplies `printf` for diagnostic output.
- External builtin under test:
  - `COMPILER_RT_ABI du_int __udivmoddi4(du_int a, du_int b, du_int* rem);`
  - The preceding comment states the expected contract: return `a / b`, and if `rem != 0`, store `a % b` through `rem`.
- Local helper:
  - `int test__udivmoddi4(du_int a, du_int b, du_int expected_q, du_int expected_r)` calls `__udivmoddi4(a, b, &r)`, compares returned quotient and stored remainder to expected values, emits a formatted error on mismatch, and returns nonzero for failure.
- Data object:
  - `du_int tests[][4]` begins at line 24. Each row is `{ dividend, divisor, expected_quotient, expected_remainder }`.

## Control Flow

- The only executable function body visible here is `test__udivmoddi4`.
- Per call, it:
  1. Declares a local `du_int r`.
  2. Calls the runtime builtin with `&r` so the remainder path is exercised.
  3. Checks both quotient and remainder.
  4. Prints one diagnostic line containing all operands and expected values when either value differs.
  5. Returns `0` on success and `1` on failure via `!(q == expected_q && r == expected_r)`.
- No loop over `tests` is visible in this chunk. The eventual driver is unresolved and appears after the test table in a later chunk.

## State And Data

- `assumption_1` is a compile-time assertion-like global:
  - `char assumption_1[sizeof(di_int) == 2*sizeof(si_int)] = {0};`
  - It ensures the double-width signed integer type is exactly two single-width integer units. If false, the array has size zero in compilers that reject zero-length arrays or otherwise trips portability diagnostics. This protects assumptions used by compiler-rt integer builtins tests.
- `tests` is a large global initializer. In this chunk, the table covers the first 20 dividend groups:
  - `0x0000000000000000`
  - `0x0000000000000001`
  - `0x0000000000000002`
  - `0x0000000000000003`
  - `0x0000000000000010`
  - `0x00000000078644FA`
  - `0x000000000747AE14`
  - `0x000000007FFFFFFF`
  - `0x0000000080000000`
  - `0x00000000FFFFFFFD`
  - `0x00000000FFFFFFFE`
  - `0x00000000FFFFFFFF`
  - `0x0000000100000000`
  - `0x0000000100000001`
  - `0x0000000100000002`
  - `0x0000000100000003`
  - `0x0000000100000010`
  - `0x00000001078644FA`
  - `0x000000010747AE14`
  - `0x000000017FFFFFFF`, partially; this group continues beyond line 2807.
- The divisor pattern for complete groups is a fixed sweep across small divisors, 32-bit boundaries, mixed constants, signed-boundary-looking unsigned values, and high 64-bit values. It includes values such as `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`, `0x100000000`, `0x8000000000000000`, and `0xFFFFFFFFFFFFFFFF`.
- The table intentionally omits division by zero in this chunk. All visible divisors are nonzero.
- Many expected results exercise key unsigned division cases:
  - Dividend zero yields quotient and remainder zero for every visible nonzero divisor.
  - Dividend smaller than divisor yields quotient zero and remainder equal to dividend.
  - Exact divisor matches yield remainder zero.
  - Boundary-adjacent divisors around 32-bit and 64-bit limits validate carry/normalization behavior in multiword division implementations.

## Dependencies

- Build/test dependencies are provided by LLVM's lit and compiler-rt infrastructure: `%clang_builtins`, `%librt`, `%run`, and `librt_has_udivmoddi4`.
- Type and ABI dependencies come from `int_lib.h`; this chunk assumes `du_int` is the unsigned double-word integer type used by compiler-rt's 64-bit builtins on the target configuration.
- Runtime dependency is the linked implementation of `__udivmoddi4`; this file only declares it and validates behavior.
- Standard library dependency is limited to `printf`, used only on failure.

## Risks And Edge Cases

- The helper always passes a non-null remainder pointer. It confirms the normal quotient-plus-remainder path, but this chunk does not test the documented `rem == 0` behavior.
- The diagnostic uses `%llX` for values of type `du_int`. This is safe only if `du_int` is ABI-compatible with `unsigned long long` on the tested configurations, which is normally true for compiler-rt's unit tests but remains a formatting assumption.
- The test table is hand-expanded and very large. Any single typo in expected quotient/remainder can create a false failure that is hard to localize without the printed operands.
- Because the chunk ends mid-initializer, syntax validity depends on later chunks providing the remaining rows, the closing `};`, and the driver.
- This chunk relies on compile-time type sizing through `assumption_1`; unusual compiler behavior around zero-sized arrays or typedef widths could affect portability diagnostics before the runtime test executes.
- No visible data row covers divisor zero. That is appropriate for C unsigned division semantics and compiler-rt builtin expectations, but it means divide-by-zero behavior is intentionally outside this test's visible scope.

## Unresolved Cross-Chunk References

- The `tests` array is not closed in this chunk. Later chunks must provide the rest of the initializer and the final `};`.
- The dividend group for `0x000000017FFFFFFF` starts at line 2743 and continues past line 2807; this chunk only includes its first 65 divisor cases.
- `main` is not visible here. Later chunks must show how `tests` is iterated, how failures are accumulated, and what exit status is returned.
- The actual implementation of `__udivmoddi4` is external to this test file and not visible in any chunk of this source file.
- Whole-file coverage questions, such as the full operand grid size and whether every chosen dividend is paired with every divisor, require merging this chunk with subsequent chunks.


### chunk_50ec4439045a_0002 lines 2808-5596

# Chunk Research: chunk_50ec4439045a_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`
Line range: 2808-5596

## Scope

This chunk is a middle slice of the `du_int tests[][4]` initializer for the compiler-rt builtins unit test for `__udivmoddi4`. It contains only data rows, each shaped as:

`{ dividend, divisor, expected_quotient, expected_remainder }`

The requested range covers 2,789 test vectors. It starts mid-block for dividend `0x000000017FFFFFFF`, then contains complete divisor sweeps for dividends from `0x0000000180000000` through `0x0000000300000001`, and ends mid-block for dividend `0x0000000300000002`.

## APIs And Data Defined

- No functions, types, macros, or exported symbols are defined in this line range.
- The data contributes rows to the file-level `du_int tests[][4]` array declared before this chunk.
- Each row feeds the test harness declared earlier in the file: `test__udivmoddi4(a, b, expected_q, expected_r)` calls `__udivmoddi4(a, b, &r)` and compares both returned quotient and out-parameter remainder.
- The covered dividend blocks are:
  - Partial: `0x000000017FFFFFFF` at lines 2808-2885, covering only the tail of its divisor sweep.
  - Complete 143-row blocks: `0x0000000180000000`, `0x00000001FFFFFFFD`, `0x00000001FFFFFFFE`, `0x00000001FFFFFFFF`, `0x0000000200000000`, `0x0000000200000001`, `0x0000000200000002`, `0x0000000200000003`, `0x0000000200000010`, `0x00000002078644FA`, `0x000000020747AE14`, `0x000000027FFFFFFF`, `0x0000000280000000`, `0x00000002FFFFFFFD`, `0x00000002FFFFFFFE`, `0x00000002FFFFFFFF`, `0x0000000300000000`, and `0x0000000300000001`.
  - Partial: `0x0000000300000002` at lines 5460-5596.
- The divisor set for full blocks has 143 nonzero unsigned 64-bit values. It mixes small divisors (`1`, `2`, `3`, `0x10`), 32-bit boundary values (`0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD` through `0xFFFFFFFF`), 33-bit and nearby values (`0x100000000` through `0x300000002` style values), probe constants using `0x078644FA` and `0x0747AE14`, and high 64-bit values such as `0x7FFFFFFF...`, `0x80000000...`, `0xFFFFFFFD...`, `0xFFFFFFFE...`, and `0xFFFFFFFF...`.

## Control Flow

There is no local control flow in this chunk; it is an array initializer. Runtime flow is supplied outside the range:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. It iterates over the whole `tests` array in source order.
3. For each row, it calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. The helper calls the compiler-rt builtin `__udivmoddi4`, compares quotient and remainder, prints a diagnostic on mismatch, and causes `main()` to return `1` on the first failing row.

The rows in this chunk therefore execute only through the global array traversal. No row has branches or per-row metadata beyond the four numeric fields.

## State And Data Effects

- The chunk initializes static test data only. It has no direct reads, writes, side effects, allocation, or I/O.
- At runtime, each row affects the local variables `r` and `q` in `test__udivmoddi4` through the call to `__udivmoddi4`.
- A mismatch for any covered vector causes diagnostic output through `printf` and terminates the test program with failure status.
- The expected results emphasize unsigned 64-bit division behavior across 32-bit limb boundaries:
  - When the divisor is larger than the dividend, the expected quotient is `0` and the expected remainder is the original dividend.
  - When the divisor equals the dividend, the expected quotient is `1` and the expected remainder is `0`.
  - Small divisors exercise multiword quotient production, for example the `0x0000000300000002` block expects quotient `0x0000000300000002` for divisor `1`, `0x0000000180000001` for divisor `2`, and `0x0000000030000000` remainder `2` for divisor `0x10`.
  - Near-dividend divisors around `0x0000000100000000`, `0x0000000200000000`, and `0x0000000300000000` check quotient transitions from `3` to `2` to `1` to `0`.
- No divide-by-zero rows are visible in this chunk; every divisor is nonzero.

## Dependencies

- Depends on `du_int`, `di_int`, `si_int`, and `COMPILER_RT_ABI` definitions from `int_lib.h`, included near the top of the file.
- Depends on the compiler-rt runtime implementation of `__udivmoddi4(du_int a, du_int b, du_int *rem)`.
- Depends on standard `printf` from `<stdio.h>` for failure diagnostics in the helper outside this chunk.
- Depends on the surrounding `tests` array declaration before line 2808 and the closing initializer after line 5596.
- Depends on the later `main()` loop to consume these vectors; this chunk alone is not a complete C translation unit or complete initializer.
- The test is gated by the lit requirement `librt_has_udivmoddi4`, declared at the top of the file.

## Risks And Invariants

- Field order is critical: each row must remain `{a, b, expected_q, expected_r}`. Swapping quotient and remainder can still compile but would invalidate the test.
- Expected quotient and remainder must satisfy unsigned division invariants: `a == b * expected_q + expected_r` and `expected_r < b`. The table is hand- or generator-sensitive data, so numeric edits are high risk.
- The `uLL` suffixes are important because many constants exceed 32 bits and must be represented as unsigned long long literals.
- The rows rely on `du_int` being a 64-bit unsigned integer. The file-level compile-time assertion `sizeof(di_int) == 2*sizeof(si_int)` is outside the chunk but supports the intended two-limb division assumptions.
- Because this range starts and ends in the middle of dividend sweeps, chunk-local analysis must not treat the first or last dividend block as complete.
- Repeated patterns are intentional. A deduplication or formatting pass that removes apparently redundant quotient-0 rows would reduce coverage for large-divisor comparisons and limb-boundary cases.
- The table does not include per-row comments, so any future regeneration must preserve exact row ordering or diagnostics will still run but source-level comparisons against generated baselines may become noisy.

## Unresolved Cross-Chunk References

- Lines before 2808 contain the start of the `tests` array, the `__udivmoddi4` declaration, the `test__udivmoddi4` helper, and the first part of the `0x000000017FFFFFFF` dividend block. In this chunk, that dividend block is only the tail beginning at divisor `0x078644FA0747AE14`.
- Lines after 5596 contain the rest of the `0x0000000300000002` dividend block, including divisors from `0xFFFFFFFF0747AE14` through `0xFFFFFFFFFFFFFFFF`, followed by the next dividend block beginning at `0x0000000300000003`.
- The array closing brace and `main()` loop are outside this range, so this chunk does not show how many total vectors are executed.
- The implementation details and algorithmic branches of `__udivmoddi4` are external to this test file; this chunk only records expected black-box behavior.
- The generator or source used to create the large Cartesian-style vector table is not visible in this range, so the rationale for the exact probe constants `0x078644FA` and `0x0747AE14` remains external.


### chunk_c568fc2c4f1f_0003 lines 5597-8385

# Chunk Research: chunk_c568fc2c4f1f_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`
Line range: 5597-8385

## Scope and Role

This chunk is a data-only slice of the compiler-rt builtins unit test for `__udivmoddi4`, the unsigned 64-bit divide-with-remainder helper. It is entirely inside the global `du_int tests[][4]` initializer and contains no function definitions, declarations, includes, macros, loops, branches, or comments.

Each row has the schema `{ dividend, divisor, expected_quotient, expected_remainder }`. The surrounding file's harness later iterates over this table and calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`, so this chunk contributes expected-value coverage rather than executable behavior of its own.

The requested line range contains 2,789 table entries. It starts in the final six rows of the `0x0000000300000002` dividend group, covers nineteen complete 143-divisor groups from `0x0000000300000003` through `0x00000010FFFFFFFD`, and ends after the first 66 rows of the `0x00000010FFFFFFFE` dividend group.

## Visible APIs and Data Surface

- The only directly visible API surface is the global `tests` table initializer shape inherited from earlier lines: `du_int tests[][4]`.
- The data type is `du_int`, supplied by `int_lib.h` outside this chunk. All literals in this range use `uLL`, matching 64-bit unsigned integer test values.
- The first column is the dividend under test. Visible dividend coverage includes boundary-style values around 32-bit limb boundaries and selected constants:
  - partial tail: `0x0000000300000002`
  - complete groups: `0x0000000300000003`, `0x0000000300000010`, `0x00000003078644FA`, `0x000000030747AE14`, `0x000000037FFFFFFF`, `0x0000000380000000`, `0x00000003FFFFFFFD`, `0x00000003FFFFFFFE`, `0x00000003FFFFFFFF`, `0x0000001000000000`, `0x0000001000000001`, `0x0000001000000002`, `0x0000001000000003`, `0x0000001000000010`, `0x00000010078644FA`, `0x000000100747AE14`, `0x000000107FFFFFFF`, `0x0000001080000000`, and `0x00000010FFFFFFFD`
  - partial beginning: `0x00000010FFFFFFFE`
- The second column is the divisor. Complete groups use a 143-value divisor grid made from small values, 32-bit edge values, and cross-limb combinations. The grid includes divisors such as `1`, `2`, `3`, `0x10`, `0x0747AE14`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD` through `0xFFFFFFFF`, nearby `0x00000001...`, `0x00000002...`, `0x00000003...`, `0x00000010...` values, and high-word combinations beginning with `0x0747AE14`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`.
- The third and fourth columns are expected quotient and remainder. They encode the invariant `dividend == divisor * expected_quotient + expected_remainder` with `expected_remainder < divisor` for every valid row.
- No divisor-zero cases are visible in this chunk.

## Control Flow

There is no local control flow in lines 5597-8385. Runtime control flow is supplied by code outside this chunk:

- `main` iterates over every row of `tests`.
- `test__udivmoddi4` calls `__udivmoddi4(a, b, &r)`.
- It compares the returned quotient and written remainder against the row's expected columns.
- On mismatch it prints a diagnostic and returns nonzero, causing the test binary to fail.

Within this chunk, ordering is still semantically useful. Rows are grouped by dividend, and within each complete group the divisor grid is repeated in a stable order. This makes the data a broad Cartesian-style regression set over selected dividend and divisor boundary values.

## State and Data Model

- This chunk contributes static test data only. It has no local mutable state.
- The mutable state affected at runtime is outside the chunk: `test__udivmoddi4` creates a local `du_int r`, passes its address to `__udivmoddi4`, and validates the resulting quotient/remainder.
- Many rows where `divisor > dividend` intentionally expect quotient `0` and remainder equal to the dividend. In this chunk there are 1,819 visible quotient-zero rows, all corresponding to divisor values larger than the visible dividend in that row.
- Equal-divisor cases in complete groups expect quotient `1` and remainder `0`, for example `0x0000000300000003 / 0x0000000300000003` and `0x00000010FFFFFFFD / 0x00000010FFFFFFFD`.
- Rows with very small divisors exercise full-width quotient generation across 64-bit values, including divisions by `1`, `2`, `3`, and `0x10`.
- Rows around `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`, and `0x0000000100000000` exercise carry/borrow and normalization behavior around 32-bit limb boundaries, which is especially relevant for a `di_int == 2 * si_int` builtin implementation.

## Dependencies

- The table depends on type definitions from `int_lib.h`, especially `du_int`, `di_int`, and `si_int`, and on the earlier compile-time size assumption that a double integer is two single integers.
- The test depends on the external runtime symbol `COMPILER_RT_ABI du_int __udivmoddi4(du_int a, du_int b, du_int *rem)`, declared earlier in the file and provided by compiler-rt builtins at link time.
- The file-level lit directives require `%clang_builtins`, `%librt`, and `librt_has_udivmoddi4`; those are outside this chunk but determine whether the table is compiled and executed.
- The table shape depends on the later `main` loop using `sizeof(tests) / sizeof(tests[0])`. Adding, removing, or corrupting rows in this chunk changes the executed test count automatically.
- Expected results appear precomputed rather than generated at runtime, so correctness depends on the generator or source that produced this literal table.

## Risks and Invariants

- Because this is a large literal table, the main risk is a transcription or generation error in one expected quotient/remainder pair. The compiler will accept most wrong values; only runtime execution of the test can catch them.
- The chunk starts and ends in the middle of dividend groups. A local-only reader must not infer the full divisor grid from the first or last visible group without consulting adjacent chunks.
- The row schema is positional, not named. Swapping expected quotient and remainder columns would compile but invalidate the test.
- All visible divisors are nonzero. This avoids undefined hardware/C division behavior in the reference concept and avoids specifying any `__udivmoddi4` divide-by-zero behavior.
- The data intentionally crosses 32-bit boundaries. Implementations that mishandle high/low word normalization, compare/subtract borrow, or quotient digit estimation are likely to fail rows with divisors near `0x0000000100000000`, `0x0000000300000000`, `0x0000001000000000`, and high-word divisor combinations.
- The expected remainder must always be strictly less than the divisor. Rows with quotient `0` and remainder equal to the dividend depend on the divisor really being larger than the dividend.
- The test uses unsigned semantics throughout. Interpreting literals with signed division rules would be wrong for values with high bits set, especially divisor combinations beginning with `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, or `0xFFFFFFFF`.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete the `0x0000000300000002` dividend group. Lines 5597-5602 are only its final six high-divisor cases; earlier divisors for that dividend are outside this range.
- The next chunk is needed to complete the `0x00000010FFFFFFFE` dividend group. This chunk ends at divisor `0x078644FA0747AE14`, and the remaining high-divisor rows continue after line 8385.
- Earlier file context defines the table declaration, the row schema by usage, `test__udivmoddi4`, the `__udivmoddi4` declaration, and the architecture/type-size assumption.
- Later file context closes the table and defines `main`, which decides how this chunk's rows are executed and how failures terminate the test.
- The actual implementation of `__udivmoddi4` is not in this source file. Any algorithmic behavior being tested, such as normalization or multiword subtraction, must be researched in compiler-rt builtin implementation files.


### chunk_f0f4c86e57cb_0004 lines 8386-11174

# Chunk Research: chunk_f0f4c86e57cb_0004

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`
Line range: 8386-11174

## Scope

This chunk is a contiguous slice of the large `du_int tests[][4]` initializer used by the `__udivmoddi4` compiler-rt builtin unit test. It contains 2,789 table rows and no declarations, functions, preprocessor directives, or standalone executable statements.

Each row has the shape:

```c
{ dividend, divisor, expected_quotient, expected_remainder },
```

The chunk begins mid-way through the dividend block for `0x00000010FFFFFFFEuLL`, after the rows with smaller divisors that are visible immediately before the range. It then covers complete dividend blocks for `0x00000010FFFFFFFFuLL`, `0x078644FA00000000uLL` through `0x078644FAFFFFFFFFuLL`, and `0x0747AE1400000000uLL` through `0x0747AE1400000010uLL`. It ends mid-way through the dividend block for `0x0747AE14078644FAuLL`; the remaining high divisors for that dividend and following dividend blocks are outside the requested range.

## APIs And Data Defined

No new callable API is defined in this chunk. The visible data contributes rows to the file-level `tests` array, declared earlier as `du_int tests[][4]`.

The surrounding harness interprets each row as:

- `tests[i][0]`: unsigned 64-bit dividend argument `a`
- `tests[i][1]`: unsigned 64-bit divisor argument `b`
- `tests[i][2]`: expected quotient from `a / b`
- `tests[i][3]`: expected remainder from `a % b`

The divisor coverage follows the file's generated grid: small divisors such as `1`, `2`, `3`, `0x10`, selected 32-bit boundary values, and 64-bit values composed from selected high and low 32-bit words. Within this chunk there are 143 distinct divisors in each complete dividend block. The visible expected outputs include:

- quotient `0` and remainder equal to the dividend when the divisor is larger than the dividend
- quotient `1` around equal or near-equal 64-bit divisor/dividend pairs
- larger quotient values for small divisors and 32-bit-scale divisors
- remainder values chosen around low-word and high-word boundary transitions

## Control Flow

There is no local control flow in this line range. Runtime control flow is provided by code outside the chunk:

1. `main` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. It iterates over every row in `tests`.
3. For each row it calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. `test__udivmoddi4` calls `__udivmoddi4(a, b, &r)`, compares returned quotient and stored remainder with the expected table values, prints a diagnostic on mismatch, and returns nonzero on failure.

This chunk therefore affects control flow only indirectly: any incorrect visible row can cause the harness to return `1` at that row and stop the test run.

## State And Data Effects

The chunk has no direct state effects. It does not mutate variables, allocate memory, branch, perform I/O, or call functions.

The data is static test state consumed at runtime by the harness. For every visible row, the expected invariant is:

```text
dividend == divisor * expected_quotient + expected_remainder
expected_remainder < divisor
divisor != 0
```

The chunk uses `uLL` integer constants so the values are compiled as unsigned long long constants and then stored in `du_int`. Correctness depends on `du_int` being the compiler-rt unsigned double-word type expected by the surrounding test.

## Dependencies

- `int_lib.h` defines compiler-rt integer types such as `du_int`, `di_int`, and `si_int`, plus `COMPILER_RT_ABI`.
- The file declares `COMPILER_RT_ABI du_int __udivmoddi4(du_int a, du_int b, du_int* rem);`; the test depends on the linked builtins runtime providing that symbol.
- The test harness uses `<stdio.h>` only for `printf` diagnostics when a row fails.
- The compile-time assertion `char assumption_1[sizeof(di_int) == 2*sizeof(si_int)]` is outside this chunk but protects an ABI/type-width assumption used by the builtin test.
- The LLVM lit directives at the top of the file require `%clang_builtins`, `%librt`, `%run`, and `librt_has_udivmoddi4`; this chunk depends on that external test configuration to build and execute the table.

## Risks And Invariants

- Because the chunk is generated-style dense data, a single mistyped hex digit can create a false failure or mask a real `__udivmoddi4` defect.
- The requested range starts and ends inside dividend blocks. An analysis limited to this chunk must not infer that the first or last visible dividend blocks are complete.
- The table deliberately tests unsigned division around 32-bit boundaries, high-bit values, and near-equality cases. Simplifying or deduplicating rows could remove coverage for carry/borrow, normalization, or quotient-estimation edge cases in the builtin implementation.
- Format and type consistency matter: replacing `uLL` constants or changing `du_int tests[][4]` would alter the intended unsigned 64-bit test semantics.
- All visible divisors are nonzero. Introducing a zero divisor would make the builtin call undefined for this test harness.
- The chunk assumes row ordering remains compatible with the full `tests` array. The harness reports only the failing values, not a generated case name, so preserving neighboring context helps diagnose failures.

## Unresolved Cross-Chunk References

- The declaration of `tests`, the `__udivmoddi4` prototype, `test__udivmoddi4`, includes, and lit directives are before this range.
- Lines immediately before 8386 contain earlier rows for dividend `0x00000010FFFFFFFEuLL`, including the smaller-divisor cases and the beginning of the high-divisor grid.
- Lines after 11174 finish the high-divisor rows for dividend `0x0747AE14078644FAuLL` and then continue with dividend `0x0747AE140747AE14uLL` and later generated blocks.
- The closing brace for `tests`, the `main` loop, and final test return behavior are outside this chunk.
- The implementation of `__udivmoddi4` lives in the compiler-rt runtime, not in this test source file, so algorithmic behavior under test must be researched in the corresponding builtins source chunk.


### chunk_7ba67f4150c4_0005 lines 11175-13963

# Chunk Research: chunk_7ba67f4150c4_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`  
Line range: 11175-13963

## Scope

This chunk is a contiguous subset of the `du_int tests[][4]` initializer for the compiler-rt builtins unit test of `__udivmoddi4`. It contains 2,789 rows. Each row has the shape `{dividend, divisor, expected_quotient, expected_remainder}` and is later consumed by the file-level `main()` loop outside this chunk.

The slice starts in the final five divisor cases for dividend `0x0747AE14078644FA`, continues through full dividend blocks from `0x0747AE140747AE14` through `0x8000000000000000`, and ends mid-block for dividend `0x8000000000000001` at divisor `0x078644FA7FFFFFFF`.

## APIs And Data Contract

- No APIs, functions, macros, includes, or type definitions are declared in this chunk.
- The visible contract is data-only: each initializer row must match the surrounding `du_int tests[][4]` declaration from earlier in the file.
- Column semantics are inherited from the harness:
  - column 0: unsigned 64-bit dividend `a`
  - column 1: unsigned 64-bit divisor `b`
  - column 2: expected result of `a / b`
  - column 3: expected result of `a % b`
- All literals use `uLL`, relying on `du_int` from `int_lib.h` and on `du_int` being compatible with unsigned 64-bit values in this test configuration.

## Control Flow

There is no executable control flow in the chunk itself. The control flow is deferred to the harness outside this chunk:

- `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
- It iterates over every row in declaration order.
- For each row, it calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
- `test__udivmoddi4()` calls the runtime builtin `__udivmoddi4(a, b, &r)`, compares the returned quotient and stored remainder against the row's expected values, prints a diagnostic on mismatch, and returns nonzero to fail the test.

The chunk therefore contributes coverage only by adding table rows to that global iteration.

## State And Coverage

The chunk mutates no runtime state directly. Its state contribution is static test data embedded into the `tests` array.

Observed coverage patterns:

- The divisor set is the same boundary-heavy grid used across the broader file: small divisors `1`, `2`, `3`, `0x10`; low 32-bit and nearby values such as `0x0747AE14`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD` through `0xFFFFFFFF`; then high-word combinations around `0x00000001`, `0x00000002`, `0x00000003`, `0x00000010`, `0x0747AE14`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`.
- Complete 143-row dividend blocks are present for dividends including `0x0747AE140747AE14`, `0x0747AE147FFFFFFF`, `0x0747AE1480000000`, `0x0747AE14FFFFFFFD`, `0x0747AE14FFFFFFFE`, `0x0747AE14FFFFFFFF`, the `0x7FFFFFFF...` block, and `0x8000000000000000`.
- The first dividend in this slice, `0x0747AE14078644FA`, is partial: only divisor values from `0xFFFFFFFF7FFFFFFF` through `0xFFFFFFFFFFFFFFFF` are visible here.
- The final dividend in this slice, `0x8000000000000001`, is partial: rows start at divisor `1` and continue through `0x078644FA7FFFFFFF`, with the remainder of that dividend block in the next chunk.
- Many rows intentionally exercise quotient-zero behavior where the divisor exceeds the dividend, making the expected quotient `0` and expected remainder equal to the dividend.
- Rows around `0x7FFFFFFFFFFFFFFF`, `0x8000000000000000`, and `0x8000000000000001` exercise the unsigned signed-boundary region where signed 64-bit interpretations would be misleading, but `du_int` division must remain purely unsigned.
- Exact division rows are present, for example divisors equal to the dividend or factors of it, with expected remainder `0`.

## Dependencies

- Depends on the surrounding file to provide the array declaration `du_int tests[][4] = { ... }`.
- Depends on earlier includes and typedefs from `int_lib.h`, especially `du_int`, `di_int`, and `si_int`.
- Depends on the external compiler-rt builtin symbol `__udivmoddi4`, declared earlier with `COMPILER_RT_ABI`.
- Depends on the test harness and LIT directives outside the chunk to build and run against `%librt` with `librt_has_udivmoddi4`.
- Depends on C integer literal handling for `uLL` constants and on the target/toolchain accepting these constants as values convertible to `du_int`.

## Risks

- Because this is generated-looking table data, individual quotient or remainder mistakes are difficult to audit manually and may only be caught by recomputing expected values independently.
- The partial chunk boundaries split logical dividend blocks. A merged file-level report must avoid treating the first and last dividend groups as complete based only on this chunk.
- A single malformed initializer row would shift or break the entire compile-time table; this chunk has no local guard beyond the compiler parsing the full initializer.
- The test intentionally omits division by zero; this is correct for defined C behavior and builtin expectations, but means this chunk does not cover zero-divisor handling.
- The data is heavily biased toward fixed boundary patterns rather than randomized or exhaustive coverage; this is good for edge cases but cannot prove all `__udivmoddi4` paths.

## Unresolved Cross-Chunk References

- The opening `0x0747AE14078644FA` dividend block begins before line 11175; earlier divisor rows for that dividend are in the previous chunk.
- The closing `0x8000000000000001` dividend block continues after line 13963; later divisor rows for that dividend are in the next chunk.
- The array declaration, function declarations, type assumptions, and the `test__udivmoddi4()` helper are outside this chunk near the top of the file.
- The `main()` loop and the closing brace of the `tests` initializer are outside this chunk near the end of the file.
- Whole-file conclusions about total row count, full operand grid completeness, and whether every divisor block is uniformly represented require merging with the other chunks.


### chunk_335903bd949a_0006 lines 13964-16752

# Chunk Research: chunk_335903bd949a_0006

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`
Line range: 13964-16752

## Scope

This chunk is a middle slice of the generated/static `du_int tests[][4]` initializer for the compiler-rt builtin unit test `udivmoddi4_test.c`. It contains 2,789 table rows and no declarations, functions, loops, conditionals, macros, or closing/opening syntax for the surrounding array.

Each row has the shape `{ dividend, divisor, expected_q, expected_r }`, where `expected_q` is the expected unsigned 64-bit quotient and `expected_r` is the expected unsigned 64-bit remainder for `dividend / divisor`.

The range starts in the middle of the dividend block for `0x8000000000000001uLL` and ends in the middle of the dividend block for `0xFFFFFFFD80000000uLL`. Fully contained dividend blocks are present for values between those two boundaries, including high-bit-set dividends near `2^63`, mixed high/low 32-bit boundary values, and `0xFFFFFFFD...` values near the top of the 64-bit unsigned range.

## APIs And Data Defined

- No callable API is defined in this chunk.
- The chunk contributes rows to the file-level global array `du_int tests[][4]`, which is declared before this range.
- The data depends on `du_int` accepting `uLL` hexadecimal literals; `du_int` is defined by compiler-rt's `int_lib.h` outside this chunk.
- Visible dividend coverage:
  - Partial block for `0x8000000000000001uLL`: 76 rows, continuing from a previous chunk.
  - Complete 143-row blocks for 18 dividends from `0x8000000000000002uLL` through `0xFFFFFFFD7FFFFFFFuLL`.
  - Partial block for `0xFFFFFFFD80000000uLL`: 139 rows, continuing into the next chunk.
- Divisors cover a fixed generated set around important unsigned division boundaries: small divisors `1`, `2`, `3`, `16`; 32-bit edge values such as `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD` through `0xFFFFFFFF`; 33-bit and nearby composites such as `0x100000000` through `0x3FFFFFFFF`; larger mixed constants `0x0747AE14...`, `0x078644FA...`; and high unsigned values from `0x7FFFFFFF00000000` through `0xFFFFFFFFFFFFFFFF`.
- The expected quotient/remainder pairs exercise cases where:
  - quotient is large and remainder is small, such as division by `1`, `2`, `3`, or `16`;
  - quotient is `1` near equal-size operands;
  - quotient is `0` when the divisor exceeds the dividend;
  - quotient is a small constant for broad high/low 32-bit divisors.

## Control Flow

There is no local control flow in this requested range. Runtime execution is supplied by the file-level test harness outside the chunk:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. It iterates over every row in `tests`.
3. Each row is passed to `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. `test__udivmoddi4` calls `__udivmoddi4(a, b, &r)`, compares the returned quotient and stored remainder against the row's expected values, prints an error on mismatch, and returns failure status.

This chunk therefore controls only data-driven execution coverage: adding, deleting, or corrupting a row changes which `__udivmoddi4` cases are exercised and what results are considered correct.

## State And Data Effects

- The chunk initializes static test data only.
- At runtime these rows are read by `main()` but not modified.
- Each row indirectly affects local variables in the harness outside this chunk: `a`, `b`, `expected_q`, `expected_r`, temporary `du_int r`, and returned `du_int q`.
- The only observable side effect associated with this data is potential diagnostic output from `printf` and process failure (`return 1`) if `__udivmoddi4` disagrees with any expected tuple.
- No divisor in the visible range is zero, preserving the unsigned division precondition.

## Dependencies

- `int_lib.h` provides `du_int`, `di_int`, `si_int`, and `COMPILER_RT_ABI`.
- The external builtin under test is declared outside this chunk as `COMPILER_RT_ABI du_int __udivmoddi4(du_int a, du_int b, du_int* rem);`.
- The test depends on compiler-rt lit configuration from the file header: `%clang_builtins`, `%librt`, `%run`, and `REQUIRES: librt_has_udivmoddi4`.
- `stdio.h` and `printf` are used by the harness outside this range for mismatch reporting.
- The expected values depend on unsigned 64-bit C arithmetic semantics and the invariant that `sizeof(di_int) == 2 * sizeof(si_int)`, checked near the top of the file outside this chunk.

## Risks And Invariants

- Table row order is not semantically important to division, but the harness runs rows sequentially and stops at the first failure; moving rows can change which failure is reported first.
- Every row must preserve the four-column contract: dividend, nonzero divisor, expected quotient, expected remainder.
- For each row the invariant should hold: `dividend == divisor * expected_q + expected_r` and `expected_r < divisor`, using unsigned 64-bit arithmetic.
- Boundary rows with quotient `0` are important for implementations that short-circuit when `a < b`; many such rows appear when a high divisor exceeds the current dividend.
- Boundary rows with quotient `1` are important for equality and near-equality cases, especially around `0x8000000000000000`, `0xFFFFFFFD...`, and adjacent divisors.
- The visible `0xFFFFFFFD...` dividend blocks stress near-maximum unsigned inputs without reaching the final `0xFFFFFFFFFFFFFFFF` block, which appears later in the file.
- Because this is generated-looking exhaustive boundary data, hand edits are risky: a single hex digit change can silently convert a valid oracle into a false expected result.
- The chunk is not syntactically standalone. It begins and ends inside `tests[][4]`, so isolated compilation or validation of this range will fail unless wrapped by neighboring chunks.

## Unresolved Cross-Chunk References

- The declaration of `tests[][4]` and the start of the initializer are before this range.
- The first visible rows for `0x8000000000000001uLL` are not the start of that dividend group; earlier divisor cases for the same dividend are in the previous chunk.
- The last visible row, `0xFFFFFFFD80000000uLL / 0xFFFFFFFF7FFFFFFFuLL`, is not the end of that dividend group; the remaining divisors `0xFFFFFFFF80000000uLL`, `0xFFFFFFFFFFFFFFFDuLL`, `0xFFFFFFFFFFFFFFFEuLL`, and `0xFFFFFFFFFFFFFFFFuLL` are in the next chunk.
- The array closing brace, `main()`, and the actual iteration over these rows are later in the file.
- The implementation of `__udivmoddi4` is not in this test file, so algorithmic branches triggered by these cases cannot be mapped from this chunk alone.


### chunk_57bedd547572_0007 lines 16753-19541

# Chunk Research: chunk_57bedd547572_0007

Source: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`
Line range: 16753-19541

## Scope

This chunk is a contiguous slice of the generated `du_int tests[][4]` initializer for the `__udivmoddi4` unit test. Each row has the shape:

```c
{ dividend, divisor, expected_quotient, expected_remainder },
```

The chunk contains 2,789 table rows. It does not define functions, types, macros, or includes locally; those are defined outside this line range. The visible data exercises unsigned 64-bit division and modulo for high dividend values near the top of the `du_int` range.

## APIs

- No API is declared or implemented inside this chunk.
- The table entries are consumed by the file-level `main()` loop outside this chunk, which calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
- The ultimate API under test is the external compiler-rt builtin:

```c
COMPILER_RT_ABI du_int __udivmoddi4(du_int a, du_int b, du_int* rem);
```

- The four fields in each visible row provide the arguments and expected result for that API: `a`, `b`, returned quotient, and stored remainder.

## Data Coverage

The chunk starts in the final four divisor cases for dividend `0xFFFFFFFD80000000`, then covers complete 143-divisor blocks for these dividends:

- `0xFFFFFFFDFFFFFFFD`
- `0xFFFFFFFDFFFFFFFE`
- `0xFFFFFFFDFFFFFFFF`
- `0xFFFFFFFE00000000`
- `0xFFFFFFFE00000001`
- `0xFFFFFFFE00000002`
- `0xFFFFFFFE00000003`
- `0xFFFFFFFE00000010`
- `0xFFFFFFFE078644FA`
- `0xFFFFFFFE0747AE14`
- `0xFFFFFFFE7FFFFFFF`
- `0xFFFFFFFE80000000`
- `0xFFFFFFFEFFFFFFFD`
- `0xFFFFFFFEFFFFFFFE`
- `0xFFFFFFFEFFFFFFFF`
- `0xFFFFFFFF00000000`
- `0xFFFFFFFF00000001`
- `0xFFFFFFFF00000002`
- `0xFFFFFFFF00000003`

It then ends after the first 68 divisor cases for dividend `0xFFFFFFFF00000010`.

The divisor grid visible in complete blocks has 143 unsigned 64-bit divisors. It combines small values (`1`, `2`, `3`, `0x10`), random-looking constants (`0x078644FA`, `0x0747AE14`), 32-bit boundary values (`0x7fffffff`, `0x80000000`, `0xfffffffd` through `0xffffffff`), values just above 32-bit boundaries (`0x100000000` through nearby offsets), shifted/high-word combinations such as `0x078644FA00000000`, and large divisors near `0xffffffffffffffff`.

The expected quotient and remainder fields include:

- Direct identity cases for divisor `1`, where quotient equals the dividend and remainder is zero.
- Small-divisor cases that produce large high-bit quotients, such as division by `2`, `3`, and `0x10`.
- Boundary-sensitive cases around `2^31`, `2^32`, `2^63`, and values just below or above the dividend.
- Zero-quotient cases where divisor is larger than dividend; the expected remainder stays equal to the dividend.
- One-quotient cases where divisor is less than or equal to the dividend but close enough that only one subtraction fits.

## Control Flow

There is no executable control flow inside this chunk. Runtime control flow is inherited from the file:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
2. It iterates through every row in declaration order.
3. Each row is passed to `test__udivmoddi4`.
4. `test__udivmoddi4` calls `__udivmoddi4(a, b, &r)`.
5. A mismatch in either quotient or remainder prints a diagnostic and causes the program to return `1`.

This chunk therefore contributes ordered test vectors to a linear table-driven test. The order has no local branching effect, but it affects which failing row is encountered first because the harness stops at the first failure.

## State

- The only state in this chunk is static initializer data for the global `tests` array.
- The rows are immutable during execution unless the C program is modified elsewhere; the harness reads each row by index.
- Expected quotient and remainder values are precomputed constants. No local formula or generator is present to recompute them.
- Divisors are all nonzero in the visible chunk, avoiding undefined hardware or C division-by-zero behavior in the expected mathematical contract.

## Dependencies

This chunk depends on file-level declarations and harness code outside the range:

- `int_lib.h` for `du_int`, `di_int`, `si_int`, and `COMPILER_RT_ABI`.
- `<stdio.h>` for the diagnostic `printf`.
- The external `__udivmoddi4` implementation supplied by compiler-rt's builtins library at test link time.
- The lit `RUN` and `REQUIRES` lines at the file top, which build with `%clang_builtins`, link `%librt`, and require `librt_has_udivmoddi4`.
- The surrounding `tests[][4]` initializer braces and the `main()` loop after the initializer.

## Risks

- Because this is generated-looking literal data, a single wrong constant silently changes the expected contract for one operand pair. The local chunk provides no derivation to audit the constant except the invariant `dividend == divisor * expected_quotient + expected_remainder` with `expected_remainder < divisor`.
- The chunk boundaries split logical dividend blocks. Line 16753 starts after most cases for `0xFFFFFFFD80000000`, and line 19541 stops midway through `0xFFFFFFFF00000010`; merged analysis must combine adjacent chunks to describe full coverage for those dividends.
- The diagnostic format uses `%llX` while operands are `du_int`; correctness depends on `du_int` being compatible with `unsigned long long` on the tested configuration, an assumption established outside this chunk.
- The table is very large, so failures stop at the first mismatching row and may hide later regressions until earlier cases pass.

## Unresolved Cross-Chunk References

- The opening of the `tests` array and the first fields of the `0xFFFFFFFD80000000` dividend block are in earlier chunks.
- The remaining divisor cases for `0xFFFFFFFF00000010`, subsequent dividend blocks up to `0xFFFFFFFFFFFFFFFF`, the closing `};`, and `main()` are in the following chunk.
- The source or script that generated this exhaustive operand grid is not visible in this chunk.


### chunk_7dfe800db349_0008 lines 19542-20629

# Chunk Research: chunk_7dfe800db349_0008

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmoddi4_test.c`  
Line range: 19542-20629

## Scope

This chunk is the tail of a large unsigned 64-bit division/modulo test vector table and the complete `main()` driver for the file. Lines 19542-20617 contain 1,076 visible table initializer rows. Line 20618 closes the table initializer, and lines 20620-20629 define `main()`.

## APIs

- `main()` is defined in this chunk. It computes `N` as `sizeof(tests) / sizeof(tests[0])`, iterates over every test vector, calls `test__udivmoddi4(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`, returns `1` on the first failing vector, and returns `0` after all vectors pass.
- `test__udivmoddi4(...)` is called but not defined in this chunk. From the call shape and table row layout, each row appears to provide dividend, divisor, expected quotient, and expected remainder for compiler-rt's unsigned double-integer division/modulo builtin.
- `tests` is referenced by `main()` and closed in this chunk, but its declaration, element type, and opening initializer are outside this chunk.

## Test Data Structure

Each visible initializer row has four `uLL` constants:

1. Dividend.
2. Divisor.
3. Expected unsigned quotient.
4. Expected unsigned remainder.

The chunk starts in the middle of the dividend group for `0xFFFFFFFF00000010uLL`, showing the remaining 75 rows for that dividend. It then includes seven full 143-row dividend groups:

- `0xFFFFFFFF078644FAuLL`, lines 19617-19759.
- `0xFFFFFFFF0747AE14uLL`, lines 19760-19902.
- `0xFFFFFFFF7FFFFFFFuLL`, lines 19903-20045.
- `0xFFFFFFFF80000000uLL`, lines 20046-20188.
- `0xFFFFFFFFFFFFFFFDuLL`, lines 20189-20331.
- `0xFFFFFFFFFFFFFFFEuLL`, lines 20332-20474.
- `0xFFFFFFFFFFFFFFFFuLL`, lines 20475-20617.

The divisor values continue the same boundary-oriented grid visible in this slice: small divisors (`1`, `2`, `3`, `0x10`), mixed 32-bit-pattern values (`0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, near-`0xFFFFFFFF`), multiword values around `0x00000001...` through `0x00000010...`, and high 64-bit values through `0xFFFFFFFFFFFFFFFF`. The expected quotient/remainder pairs exercise exact division, off-by-one divisors, high-bit boundaries, divisor-greater-than-dividend cases, and maximum unsigned 64-bit operands.

## Control Flow

The only executable control flow in this chunk is `main()`:

- Calculate `N` from the full `tests` array size.
- Initialize loop variable `i`.
- For every row, call `test__udivmoddi4` with the four columns from `tests[i]`.
- If any call reports failure with a nonzero return value, immediately return process status `1`.
- If no failures occur, return process status `0`.

There is no data-dependent branching in this chunk other than fail-fast test termination.

## State

- The visible state is static test data plus local automatic variables in `main()`.
- `tests` is read-only from this chunk's perspective after initialization. `main()` never mutates the table.
- `N` is derived at runtime/compile time from the compiled array object, so appending or removing initializer rows elsewhere automatically changes the iteration count.
- `i` is an unsigned loop counter scoped to `main()`.

## Dependencies

- The chunk depends on the earlier declaration and opening initializer of `tests`.
- The chunk depends on the earlier declaration/definition of `test__udivmoddi4`.
- The semantic target is compiler-rt's `__udivmoddi4` behavior, although the builtin itself is not directly referenced in this chunk.
- It relies on C unsigned 64-bit constants with the `uLL` suffix being wide enough to hold all table values.

## Risks

- Because this chunk starts mid-initializer, the first visible dividend group is incomplete without prior lines; merged analysis must combine it with the preceding chunk.
- The table is manually materialized and very large, so a single incorrect expected quotient or remainder would only be caught by the runtime test failure, not by local structure.
- `main()` stops at the first failing case. That is normal for unit-test exit status, but it means one run reports only the earliest failure in array order.
- `N` is stored as `unsigned`; this is safe for the visible table size and likely for this file, but it is still a narrowing conversion from `sizeof`'s `size_t` result.

## Unresolved Cross-Chunk References

- The declaration and type of `tests` are outside this range.
- The earlier rows for the `0xFFFFFFFF00000010uLL` dividend group are outside this range.
- The implementation and return contract of `test__udivmoddi4` are outside this range.
- Any includes, typedefs, compiler-rt test macros, and builtin declarations needed to compile the file are outside this range.

