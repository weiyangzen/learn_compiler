# Research: sources/gcc/libstdc++-v3/testsuite/20_util/stdbit/2_neg.cc

## Purpose
Negative compile test for the C++26 `<stdbit.h>` type-generic functions. It confirms the mandated constraint that these APIs accept only unsigned integer types.

## Important APIs/data structures
- Type-generic `<stdbit.h>` functions: `stdc_leading_zeros`, `stdc_leading_ones`, `stdc_trailing_zeros`, `stdc_trailing_ones`, `stdc_first_*`, `stdc_count_*`, `stdc_has_single_bit`, `stdc_bit_width`, `stdc_bit_floor`, `stdc_bit_ceil`.
- DejaGnu directives `dg-error` and `dg-prune-output`.

## Control flow
- `test_mandates()` invokes every generic bit API twice with invalid arguments: signed integer literal `1` and floating literal `1.0`.
- Each call is annotated with `dg-error "here"` so successful behavior is compilation failure at each use site.
- File-end `dg-prune-output` directives suppress noisy secondary diagnostics and keep the expected failure focused on the primary constraint violation.

## Dependencies
- Public header: `<stdbit.h>`.
- DejaGnu compile-only infrastructure for expected diagnostics.

## Integration points
- Complements `1.cc` by covering the rejection path for the same API family.
- Acts as a regression guard for overload resolution and constraint wording in libstdc++’s `<stdbit.h>` implementation.

## Risks
- The test is intentionally tied to diagnostic production; changes in implementation strategy can alter wording or the number of secondary errors.
- Passing plain `1` relies on it being `int`; if test patterns were generalized carelessly, the mandate coverage could weaken.
- The `"here"` markers validate location more than exact text, so some classes of incorrect but failing diagnostics could still pass.

## Test/build signals
- `// { dg-do compile { target c++26 } }` makes this a compile-fail test in C++26 mode.
- Expected outcome is compilation failure at each annotated call site.
- `dg-prune-output` lines indicate the maintainer expects implementation-specific extra diagnostics and explicitly filters them.
