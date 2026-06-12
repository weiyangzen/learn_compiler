# Research: sources/llvm-project/libc/src/__support/macros/optimization.h

## Purpose
Defines branch prediction, loop unroll, and math behavior configuration macros for libc.

## Important APIs/Data Structures
- `LIBC_LIKELY` and `LIBC_UNLIKELY` wrap `__builtin_expect` through a bool-preserving template.
- `LIBC_LOOP_NOUNROLL` and `LIBC_LOOP_UNROLL` select compiler pragmas for Clang/GCC/MSVC.
- `LIBC_MATH_*` constants and derived `LIBC_MATH_HAS_*` macros describe math implementation options.

## Control Flow
- Compiler-specific loop pragmas are selected through compiler property macros.
- `LIBC_MATH` defaults to zero and bitmask tests enable option-specific macros.
- The bool expectation helper prevents accidental non-bool conditions from silently passing through.

## Dependencies
- Depends on attributes/config and compiler properties.
- Uses `__builtin_expect`, with MSVC shim behavior supplied by config.

## Integration Points
- Used throughout hot libc code for branch annotations and math implementation feature selection.
- Math flags influence accuracy, table size, errno, and exception behavior in downstream math functions.

## Risks
- Changing math option bit assignments would affect all compile-time configuration users.
- The `#error "Unhandled compiler"` branch means new compilers must be added explicitly.

## Test/Build Signals
- Compiler matrix builds should validate loop pragma definitions for Clang, GCC pre/post 8, MSVC, and unsupported compiler handling.
- Math configuration tests should verify derived macros for each bitmask combination.
