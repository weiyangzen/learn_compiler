# Research: sources/llvm-project/libcxx/test/std/language.support/support.runtime/cstdlib.pass.cpp

## Purpose
This runtime conformance test covers C runtime support header import and namespace exposure. The in-file synopsis focuses on: test <cstdlib>; std::aligned_alloc tested in cstdlib.aligned_alloc.compile.pass.cpp.

## Important APIs/Data Structures
Includes `<cstdlib>`, `<cassert>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Important local declarations include `template <class TestType, class IntType>`; `void test_div_struct() `; `static_assert(sizeof(obj) >= sizeof(IntType) * 2, ""); // >= to account for alignment.`; `static_assert((std::is_same<decltype(obj.quot), IntType>::value), "");`; `static_assert((std::is_same<decltype(obj.rem), IntType>::value), "");`; `template <class T, class = decltype(std::abs(std::declval<T>()))>`. The focus is standard C runtime names made available through the corresponding C++ header and, where applicable, both global and `std::` namespaces.

## Control Flow
The control flow enters `main` and runs a linear sequence of conformance checks, uses helper test functions or overload probes to keep individual cases isolated, uses 62 runtime `assert` checks, uses 61 `static_assert` checks. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<cstdlib>`, `<cassert>`, `<type_traits>`, `<utility>`; local libc++ test support headers `"test_macros.h"`; lit directives `UNSUPPORTED: LIBCXX-ANDROID-FIXME && target={{.+}}-android{{(eabi)?(21|22|23|24|25)}}`; `XFAIL: LLVM-LIBC-FIXME`.

## Integration Points
Integrates with C library forwarding headers, libc namespace import policy, and platform availability for C runtime facilities.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage.

## Test/Build Signals
Expected as a runtime conformance test in the libc++ lit suite. A successful signal is compilation plus clean execution with all `assert` checks passing. Relevant in-file directives: `UNSUPPORTED: LIBCXX-ANDROID-FIXME && target={{.+}}-android{{(eabi)?(21|22|23|24|25)}}`; `XFAIL: LLVM-LIBC-FIXME`.
