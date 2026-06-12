# Research: sources/llvm-project/libcxx/test/std/language.support/support.runtime/cstdalign.compile.pass.cpp

## Purpose
This compile-only conformance test covers C runtime support header import and namespace exposure. The in-file synopsis focuses on: test <cstdalign> // deprecated in C++17, removed in C++20, but still provided by libc++ as an extension.

## Important APIs/Data Structures
Includes `<cstdalign>`. The focus is standard C runtime names made available through the corresponding C++ header and, where applicable, both global and `std::` namespaces.

## Control Flow
The control flow is validated by compiling the file under the libc++ test harness. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<cstdalign>`; lit directives `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`; `UNSUPPORTED: c++03`.

## Integration Points
Integrates with C library forwarding headers, libc namespace import policy, and platform availability for C runtime facilities.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage; standard-version gates and deprecation warnings must stay aligned with libc++ policy.

## Test/Build Signals
Expected as a compile-only conformance test in the libc++ lit suite. A successful signal is clean compilation; runtime execution is not required. Relevant in-file directives: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`; `UNSUPPORTED: c++03`.
