# Research: sources/llvm-project/flang/lib/Evaluate/integer.cpp

## Purpose
`integer.cpp` explicitly instantiates the arbitrary-precision-style `value::Integer` template for the bit widths used by Flang evaluate, and verifies key storage configuration assumptions with compile-time assertions.

## Important APIs and Data Structures
- `value::Integer<bits, ...>` is the integer scalar implementation declared in `flang/Evaluate/integer.h`.
- Explicit instantiations are provided for 8, 16, 32, 64, 80, and 128 bits.
- The 80-bit instantiation uses `isHostLittleEndian`, 16-bit parts, 32-bit accumulators, and a 128-bit intermediate parameter.
- `static_assert`s verify `partBits` and `Part` type choices for representative widths.

## Control Flow
There is no runtime control flow. The translation unit forces code generation for selected integer template specializations and fails compilation if the storage configuration does not match expected part widths and unsigned part types.

## Dependencies
- `flang/Evaluate/integer.h` defines `Integer`, `isHostLittleEndian`, part-selection logic, arithmetic operations, and public integer APIs.
- Standard fixed-width integer types are indirectly required through the header.

## Integration Points
- Other evaluate code can use these integer widths without repeatedly instantiating all template bodies in every translation unit.
- Integer kinds back constant folding, shape/subscript arithmetic, BOZ handling, real conversions, and integer exponent logic.
- The file is included in the `FortranEvaluate` library build.

## Risks
- If `integer.h` template parameters change, this file must stay in sync or code generation/link behavior can drift.
- The 80-bit specialization is host-endian-aware, so assumptions about byte layout can affect serialization or interoperability with raw images.
- Static assertions cover storage configuration, not full arithmetic semantics; arithmetic regressions need separate tests.

## Test and Build Signals
- A normal `FortranEvaluate` build is the primary signal for template instantiation and static-assert success.
- Functional tests should exercise integer folding for each instantiated width, especially boundary values, sign extension, division, shifts, comparisons, and conversions to/from real or character formatting.
