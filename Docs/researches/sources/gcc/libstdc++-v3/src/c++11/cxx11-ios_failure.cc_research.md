# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-ios_failure.cc

## Purpose
This file implements the C++11 ABI version of `ios_base::failure` and preserves catch-compatibility with the older GCC 4-era `ios::failure` type. It is a targeted ABI-bridge layer for stream exceptions.

## Important APIs/Data Structures
It defines three `ios_base::failure` constructors, its destructor, `what()`, and two overloads of `__throw_ios_failure`. Under RTTI it also defines the internal `__ios_failure` wrapper and custom `__iosfail_type_info` upcast logic.

## Control Flow
Normal construction delegates to `system_error`. The interesting path is exception throwing: `__throw_ios_failure` constructs `__ios_failure`, whose constructor also materializes an opaque old-style failure object in `buf`; during catch matching, `__iosfail_type_info::__do_upcast` redirects handlers for the legacy type to that embedded buffer.

## Dependencies
The file includes `<ios>`, `<bits/functexcept.h>`, and `<cxxabi.h>`, and optionally `libintl.h` for translated messages. It also depends on helper functions declared as externs from `src/c++98/ios_failure.cc`.

## Integration Points
This code sits directly on iostream error paths and exception dispatch. Any stream buffer operation that throws via `__throw_ios_failure` relies on these definitions to remain catchable by both new-ABI and legacy handlers.

## Risks
The RTTI bridge depends on size, alignment, and typeinfo behavior matching assumptions enforced in the old implementation. If those invariants drift, exception interoperability breaks in subtle ways.

## Test/Build Signals
Dual ABI is mandatory and RTTI changes behavior materially. The most important validation is cross-ABI exception tests proving that thrown stream failures can be caught as both the new and old `ios::failure` representations.
