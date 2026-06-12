# Research: sources/llvm-project/libc/include/llvm-libc-types/struct_lconv.h

## Purpose
- Defines the LLVM libc public type fragment `struct_lconv`.
- This header is a leaf or near-leaf ABI declaration consumed by generated public headers and by neighboring type definitions.

## Important APIs/Data Structures
- `struct lconv` layout fields include: `char *decimal_point`, `char *thousands_sep`, `char *grouping`, `char *mon_decimal_point`, `char *mon_thousands_sep`, `char *mon_grouping`, `char *positive_sign`, `char *negative_sign`, `char *currency_symbol`, `char frac_digits`, `char p_cs_precedes`, `char n_cs_precedes`, `char p_sep_by_space`, `char n_sep_by_space`, `char p_sign_posn`, `char n_sign_posn`, `char *int_curr_symbol`, `char int_frac_digits`, `char int_p_cs_precedes`, `char int_n_cs_precedes`.

## Control Flow
- There is no executable runtime control flow; the file contributes declarations at preprocessing and compile time.
- Compilation exposes the typedef or record directly behind the include guard.

## Dependencies
- Uses only C declarations and preprocessor guards; there is no linked object-code dependency.

## Integration Points
- Included by generated LLVM libc public headers through YAML `types` entries or by adjacent type fragments.
- Consumers usually include a public libc header rather than this internal type fragment directly.

## Risks
- Changing size, signedness, alignment, or field order can break source compatibility or binary ABI for public libc headers.
- Struct and union layouts must remain consistent with the target platform ABI and any kernel-visible structures they mirror.

## Test/Build Signals
- A successful LLVM libc header build or install step should compile this fragment through the generated public headers.
- Compile-only tests that include the relevant public header are the first signal for missing includes, bad guards, or syntax errors.
- ABI-sensitive changes should be paired with size/alignment/static-assert coverage or target-specific compile checks.
