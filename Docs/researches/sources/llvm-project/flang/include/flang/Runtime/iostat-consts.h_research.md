# Research: sources/llvm-project/flang/include/flang/Runtime/iostat-consts.h

## Purpose
Defines the `Iostat` enumeration used by runtime I/O APIs to report no condition, EOF/EOR, flush limitations, exported ISO_FORTRAN_ENV values, and runtime-specific I/O errors.

## Important APIs/Data Structures
- `enum Iostat` in `Fortran::runtime::io`.
- Standard/exported values: `IostatOk`, `IostatEnd`, `IostatEor`, `IostatUnflushable`, and `IostatInquireInternalUnit`.
- Runtime-specific positive error values beginning at `IostatGenericError = 1001`.

## Control Flow
No executable control flow. I/O runtime functions return or store these enum values, especially from `EndIoStatement` and unit-number checks.

## Dependencies
Includes `magic-numbers.h`, which supplies ABI-visible negative and exported status values.

## Integration Points
Used by `io-api.h` and runtime I/O implementation. Values must match predefined module constants where exported and must preserve Fortran semantics that EOF/EOR and unflushable flush are negative while errors are positive.

## Risks
Changing numeric values can break Fortran module constant compatibility or caller branch behavior. Reusing errno values as positive IOSTAT values requires avoiding collisions with internal codes where meaningful.

## Test/Build Signals
Tests should verify EOF, EOR, flush, internal-unit inquire, and representative error conditions produce expected signs and values. Module tests should confirm ISO_FORTRAN_ENV constants match these definitions.
