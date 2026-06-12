# Research: sources/llvm-project/compiler-rt/include/sanitizer/tysan_interface.h

## Purpose

`tysan_interface.h` is the public TypeSanitizer interface header, currently acting as an include/linkage placeholder with no declared runtime entry points.

## Important APIs/Data Structures

There are no public TySan functions or data structures in this file. It only establishes include guards, includes sanitizer common definitions and `stdlib.h`, and opens/closes `extern "C"` for future APIs.

## Control Flow

No runtime control flow is declared here. Including the header has no behavioral effect beyond making a stable header path available.

## Dependencies

The file depends on `sanitizer/common_interface_defs.h` and `stdlib.h`.

## Integration Points

The header reserves a public sanitizer interface location for TypeSanitizer and allows client code to include it without conditionalizing on API availability.

## Risks

Because no APIs are declared, users cannot infer runtime capabilities from this header alone. Future additions must preserve C/C++ compatibility and avoid surprising existing include-only users.

## Test/Build Signals

Build signals are successful inclusion from C and C++ translation units. There are no direct runtime signals from this header until TypeSanitizer public APIs are added.
