# Research: sources/llvm-project/compiler-rt/lib/interception/tests/interception_linux_test.cpp

## Purpose

`interception_linux_test.cpp` tests Linux interception setup, dynamic-loader helpers, real-function calls, and coexistence with foreign interceptors.

## Important APIs and Data Structures

The file declares real functions for `isdigit`, `isalpha`, `isalnum`, and `islower`, defines interceptors for `malloc`, a dummy missing function, and ctype-style functions, and uses shared counters to verify call ordering.

## Control Flow

`InterceptFunction` tests direct helper behavior for successful, mismatched, and missing symbols. `Basic` installs the `isdigit` interceptor and checks that public calls hit the wrapper while `REAL(isdigit)` bypasses it. `DsoHelpers` verifies `dlopen`/`dlsym` wrappers. Foreign override tests assert whether sanitizer interceptors are overridden or still reachable through trampolines.

## Dependencies

The test depends on `interception/interception.h`, GoogleTest, Linux platform macros, libc ctype/malloc symbols, and dynamic loader availability.

## Integration Points

The test validates the Linux macros and implementation used by sanitizer runtimes. It pairs with `interception_linux_foreign_test.cpp` for strong foreign symbol definitions.

## Risks

Results depend on ELF symbol preemption, weak aliases, and trampoline support. The file disables ctype header declarations to avoid conflicts, so changing includes can alter symbol binding.

## Test/Build Signals

Signals include passing `InterceptFunction`, `Basic`, `DsoHelpers`, `ForeignOverrideDirect`, `ForeignOverrideIndirect`, and `ForeignOverrideThree` tests on Linux.
