# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/16_hermite/compile_2.cc

## Purpose
This is the `<tr1/math.h>` counterpart to the Hermite compile smoke test. It verifies that the C-style TR1 math header exports unqualified `hermite` names and accepts the expected `(unsigned int, floating)` argument forms.

## Important APIs/data structures
- `hermite`, `hermitef`, `hermitel`.
- Local argument values `xf`, `xd`, `xl` and shared degree `n`.

## Control flow
`test01()` constructs inputs, calls each unqualified API, and returns. The absence of `main` or `VERIFY` means the only expected signal is successful compilation.

## Dependencies
- `<tr1/math.h>`.
- DejaGnu `dg-do compile`.

## Integration points
The file extends coverage of the Hermite public API to the alternate header path used by legacy or C-header-oriented consumers. It is part of the compatibility contract around TR1 math declarations.

## Risks
- No runtime or link-time validation.
- It checks only the exact signature form used in the file, not broader namespace interactions or conversions.
- Semantic regressions would not be visible here.

## Test/build signals
- Compile-only harness configuration marks this as a declaration-presence test.
- The near one-to-one correspondence with `compile.cc` shows intentional parity testing between `<tr1/cmath>` and `<tr1/math.h>`.
