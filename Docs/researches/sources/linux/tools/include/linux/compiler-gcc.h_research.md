# Research: sources/linux/tools/include/linux/compiler-gcc.h

## Purpose
Defines GCC-family compiler attributes and helpers used by the tools compiler abstraction.

## Important APIs/data structures
`GCC_VERSION`, `fallthrough`, `__compiletime_error`, `__must_be_array`, `__pure`, `noinline`, `__packed`, `__noreturn`, `__aligned`, `__printf`, and `__scanf`.

## Control flow
The header refuses direct inclusion unless `linux/compiler.h` is active, then conditionally maps features based on `__has_attribute`.

## Dependencies
Requires compiler predefined macros and `BUILD_BUG_ON_ZERO`/`__same_type` from the surrounding compiler/build-bug include chain.

## Integration points
Included by `linux/compiler_types.h` under `__GNUC__`, feeding many other headers with attributes and diagnostics.

## Risks
Direct inclusion intentionally fails. Attribute availability varies across GCC and Clang compatibility modes.

## Test/build signals
Build with GCC and Clang; warnings around format attributes, fallthrough, and compile-time errors are useful signals.
