# Research: sources/llvm-project/flang/include/flang/Evaluate/intrinsics.h

## Purpose
This header declares the intrinsic procedure table and call-matching interfaces used by semantic analysis and folding to identify, validate, and characterize Fortran intrinsic calls.

## Important APIs/data structures
`CheckAndRearrangeArguments` validates missing, excess, and duplicated actual arguments and orders them according to dummy keywords.

`CallCharacteristics` identifies a call name and whether it is a subroutine call. `SpecificCall` pairs a resolved `SpecificIntrinsic` with ordered actual arguments. `SpecificIntrinsicFunctionInterface` extends procedure characteristics with a generic name and a restricted-specific marker.

`IntrinsicClass` models table 16.1 classes. `IntrinsicProcTable` is a pimpl-backed table configured from default kinds. It exposes intrinsic-name classification, generic-name lookup, call probing, specific intrinsic function probing, builtins supply, dump, and invalid/builtin intrinsic names.

## Control flow
`IntrinsicProcTable::Configure` builds a table for default kinds. Call resolution uses `Probe`, which transfers arguments into dummy order only on success. Specific-name lookup returns procedure interface data if a specific intrinsic is recognized.

## Dependencies
The header includes call, characteristics, type, parser message/char-block, default kinds, memory, optional, and string support. It forward-declares semantic `Scope`.

## Integration points
`FoldingContext` stores an `IntrinsicProcTable` reference. Semantic expression analysis uses this table for intrinsic statements, generic resolution, and call validation. Builtin module support exposes intrinsic-derived types such as team-related types.

## Risks
Argument reordering is stateful and must leave actuals untouched on failed probes. MIN/MAX have special handling for arguments beyond the first two. Intrinsic classification must track language standard evolution and target default kinds.

## Test/build signals
Tests should cover intrinsic name classification, dual function/subroutine names, restricted specific intrinsics, missing/excess/duplicate keyword diagnostics, argument ordering preservation on failure, and builtins supply effects.
