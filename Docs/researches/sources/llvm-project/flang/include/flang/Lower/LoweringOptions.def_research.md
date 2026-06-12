# Research: sources/llvm-project/flang/include/flang/Lower/LoweringOptions.def

## Purpose
`LoweringOptions.def` is the macro database of Flang lowering options. It is included by `LoweringOptions.h` and any other user that defines `LOWERINGOPT` or `ENUM_LOWERINGOPT`.

## Important APIs/Data Structures
- `LOWERINGOPT(Name, Bits, Default)` describes unsigned bitfield options.
- `ENUM_LOWERINGOPT(Name, Type, Bits, Default)` describes enum-like options stored in bitfields.
- Options include transpose optimization, underscoring, parenthesis protection, integer overflow wrapping, LHS reallocation, global zero initialization, array repacking, CUDA runtime checks, external RTTI suppression, complex division lowering, MLIR diagnostics registration, debug USE preservation, and FP max/min behavior.

## Control Flow
The file requires `LOWERINGOPT` to be defined and provides a default `ENUM_LOWERINGOPT` expansion that delegates to `LOWERINGOPT`. Inclusion expands one line per option and then undefines both macros.

## Dependencies
It is a macro include file and has no direct includes. The enum option references `Fortran::common::FPMaxminBehavior`, so include sites must make that type visible when needed.

## Integration Points
`LoweringOptions.h` uses this file to define bitfield storage and typed getters/setters. Driver and lowering configuration code can use the same database to initialize defaults and expose command-line options.

## Risks
Bit widths must be large enough for option values, especially enum-backed values. Defaults are encoded in the database but initialization depends on implementation code outside this header. Adding an option requires all macro users to remain compatible.

## Test/Build Signals
Build failures catch missing type visibility or macro expansion breakage. Option tests should verify defaults and that driver flags affect lowering behavior such as LHS reallocation, repacking, CUDA checks, and FP max/min semantics.
