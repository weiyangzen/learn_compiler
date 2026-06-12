# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/long_double.cc

## Purpose
This runtime regression test in `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/long_double.cc` verifies `std::to_chars` for `long double`, especially hexadecimal formatting, nearby-value uniqueness, precision handling, and buffer-too-small signaling through the public libstdc++ interface.

## Important APIs/Data Structures
Key standard-library surfaces exercised here: `to_chars`, `from_chars`, `chars_format::hex`, `chars_format::fixed`, `chars_format::scientific`, `chars_format::general`, `errc::value_too_large`, `__cpp_lib_to_chars`, `VERIFY`.
Scenario entry points are split across `test01`, `test02`, which isolate specific assertions.
Direct header dependencies in the test source: `<charconv>`, `<cmath>`, `<cstring>`, `<iterator>`, `<optional>`, `<limits>`, `testsuite_hooks.h`.

## Control Flow
The file organizes coverage around `test01`, `test02` and invokes them from `main()` when execution is required.
The test uses explicit loops to sweep multiple values, formats, precisions, or comparison cases instead of checking a single exemplar.
Local lambdas consolidate repeated validation logic, which is especially important where the same conversion is checked through several oracles.
Runtime validation relies on `VERIFY`, matching the normal libstdc++ testsuite convention.

## Dependencies
Standard headers under direct test/use: `<charconv>`, `<optional>`, `<limits>`, `<cmath>`, `<cstring>`, `<iterator>`.
`testsuite_hooks.h` supplies the `VERIFY` macro used for runtime assertions.
DejaGnu directives shape the environment: `// { dg-do run { target { c++17 && large_long_double } } }`; `// { dg-do compile { target { c++17 && { ! large_long_double } } } }`; `// { dg-xfail-run-if "Non-conforming printf (see PR98384)" { *-*-solaris* *-*-darwin* } }`; `// { dg-xfail-run-if "from_chars limited to double-precision" { aarch64-*-vxworks* i*86-*-vxworks* x86_64-*-vxworks* } }`; `// { dg-require-effective-target ieee_floats }`; `// { dg-require-effective-target size32plus }`; `// { dg-require-cmath "" }`.
The test also depends on C-library formatting as a reference oracle, which makes platform libc behavior part of the effective dependency set.

## Integration Points
The file exercises libstdc++ through public standard headers rather than private internals, so it validates the user-visible contract.
Feature-test macros are part of the integration surface here, binding the implementation to the WG21-advertised availability/version contract.
Its results matter to any caller relying on allocation-free formatting/parsing, including code that treats charconv behavior as locale-independent and exact.

## Risks
Target-specific expected-failure handling means green results do not imply full cross-platform agreement.
Reference-oracle dependence on libc formatting/parsing can hide implementation bugs behind platform quirks or produce conservative comparisons.

## Test/Build Signals
Execution signal: this file must compile and run successfully on matching targets.
Language/target gating: `// { dg-do run { target { c++17 && large_long_double } } }`; `// { dg-do compile { target { c++17 && { ! large_long_double } } } }`.
Additional testsuite signals: `// { dg-xfail-run-if "Non-conforming printf (see PR98384)" { *-*-solaris* *-*-darwin* } }`; `// { dg-xfail-run-if "from_chars limited to double-precision" { aarch64-*-vxworks* i*86-*-vxworks* x86_64-*-vxworks* } }`; `// { dg-require-effective-target ieee_floats }`; `// { dg-require-effective-target size32plus }`; `// { dg-require-cmath "" }`.
