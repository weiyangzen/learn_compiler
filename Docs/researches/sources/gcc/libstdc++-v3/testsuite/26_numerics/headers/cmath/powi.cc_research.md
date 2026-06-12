# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/powi.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It checks exponent-taking `pow` forms that mix floating bases with integral exponents.

## Important APIs/Data Structures
- Primary headers under test: <cmath>.
- Testsuite helper dependencies: <testsuite_hooks.h>.

## Control Flow
- The core work sits in helper functions (test01). In this mode the compiler or linker outcome is the real signal rather than sustained runtime behavior.

## Dependencies
- Direct includes: <cmath>, <testsuite_hooks.h>.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.

## Risks
- The test is small and targeted, so its main risk is narrow scope: it locks down one contract slice but not adjacent behaviors.

## Test/Build Signals
- Primary DejaGNU mode: `unspecified`.
- Assertion surface: `16` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01_do, test01, main.
