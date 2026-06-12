# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Complex.cpp

## Purpose
`Complex.cpp` implements the small `fir::factory::Complex` helper used by FIR lowering to inspect MLIR complex types and construct complex values from real and imaginary parts. It centralizes the mechanics of creating an undefined complex value and inserting the two components.

## Important APIs and Data Structures
- `fir::factory::Complex::getComplexPartType(mlir::Type)` casts an MLIR complex type and returns its element type.
- `fir::factory::Complex::getComplexPartType(mlir::Value)` forwards to the type overload.
- `fir::factory::Complex::createComplex(mlir::Type, mlir::Value, mlir::Value)` creates a complex value of an explicit complex type.
- `fir::factory::Complex::createComplex(mlir::Value, mlir::Value)` asserts both parts have the same type, creates `mlir::ComplexType` from that part type, and delegates to the explicit-type overload.
- The helper depends on the `Complex.h` template operations for inserting `Part::Real` and `Part::Imag`; this source file provides the concrete factory bodies.

## Control Flow
- Complex part type inquiry is direct: cast the input type to `mlir::ComplexType` and read `getElementType()`.
- Explicit complex construction emits `fir::UndefOp` for the destination complex type, inserts the real part, then inserts the imaginary part into that intermediate value.
- Implicit complex construction validates matching part types, constructs the MLIR complex type, and follows the same insert flow.

## Dependencies
- Includes only `flang/Optimizer/Builder/Complex.h`.
- Uses `mlir::ComplexType`, `mlir::Type`, `mlir::Value`, and `fir::UndefOp`.
- Uses builder/location state held by the `Complex` helper object.

## Integration Points
- `FIRBuilder.cpp` uses this helper for semantic conversions between real/integer and complex values and for generating zero/one complex constants.
- Other lowering code can use it to avoid duplicating insert-value details for complex construction.
- The helper assumes upstream type checking has already established complex element compatibility.

## Risks
- `getComplexPartType` uses `mlir::cast`, so non-complex input types are a hard assertion-style failure.
- The overload without explicit result type only checks real and imaginary parts have identical types; callers needing a wider or otherwise preselected complex type must use the explicit-type overload.
- Correctness depends on the insertion helpers in `Complex.h`; this file does not independently validate component ordering beyond calling `Part::Real` before `Part::Imag`.

## Test and Build Signals
- Conversion tests should verify integer/real-to-complex produces real part conversion plus zero imaginary part, and complex-to-real/integer extracts the real part.
- Constant generation tests should verify complex zero and one constants have the correct element type and component values.
- Build failures would likely appear as type assertion failures in FIR/MLIR tests that construct or convert complex values.
