# Research: sources/llvm-project/libclc/opencl/lib/generic/conversion/convert_integer.inc

## Purpose
Provides generated integer conversion definitions, including rounding-mode suffixed wrappers.

## Important APIs/Data Structures
Important entry points/data structures are functions `__CLC_DEFINE_FUNCTION_ROUNDING_MODE_IMPL`; macros `__CLC_DEFINE_FUNCTION_ROUNDING_MODE_IMPL(TYPE_SRC, MODE)`, `__CLC_DEFINE_FUNCTION_ROUNDING_MODE(MODE)`.

## Control Flow
Control flow is preprocessor driven: source/destination type macros and rounding suffix macros expand into the full family of conversion declarations or wrapper bodies.

## Dependencies
It depends on libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; conversion tests for rounding suffixes and saturation behavior from the including frontends.
