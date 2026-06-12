# Research: sources/llvm-project/flang/lib/Evaluate/host.h

## Purpose
`host.h` defines the bridge between Flang's abstract intrinsic scalar types and C++ host hardware types. It also declares the floating-point environment helper used by host-runtime constant folding.

## Important APIs and Data Structures
- `HostFloatingPointEnvironment` declares setup/restore methods, manual `SetFlag()`, and inspection of hardware subnormal-control and flag reliability.
- `UnsupportedType` marks Fortran intrinsic types with no safe host representation.
- `HostTypeHelper<FTN_T>`, `HostType<FTN_T>`, and `HostTypeExists<T...>()` map Fortran evaluate types to host types.
- `CastHostToFortran<FTN_T>()` and `CastFortranToHost<FTN_T>()` convert between host values and `Scalar<FTN_T>`.
- `FortranTypeHelper<HOST_T>`, `FortranType<HOST_T>`, and `FortranTypeExists<HT...>()` reverse-map host types into evaluate types.

## Control Flow
The file is mostly compile-time logic. Template specializations map integer kinds to fixed-width integer types, real kinds to IEEE `float`, `double`, x87 `long double`, or quad precision, complex kinds to `std::complex` or `__complex128`, logical kinds to byte storage for kinds up to eight, and character kinds to evaluate character scalars. Reverse lookup constructs a tuple of all mapped intrinsic types and finds the index of a host type within that generated tuple.

Conversion helpers use reinterpretation for layout-compatible scalars, piecewise conversion for padded complex cases, and `memcpy` for 80-bit real to avoid legitimate compiler warnings around padded `long double`.

## Dependencies
- `flang/Evaluate/type.h` for `Type`, `TypeCategory`, `Scalar`, `AllIntrinsicTypes`, and type utilities.
- Optional quadmath wrapper and `flang/Common/float128.h` when `HAS_QUADMATHLIB` is defined.
- C++ standard headers for floating environment state, complex numbers, integer widths, numeric limits, strings, and type traits.

## Integration Points
- `intrinsics-library.cpp` relies on `HostType`, `FortranType`, and the cast helpers to build host runtime folders from C++ function signatures.
- `host.cpp` implements the declared floating-point environment methods.
- Build configuration controls quad precision availability through `HAS_QUADMATHLIB`.

## Risks
- The mappings are intentionally conservative; if a host type does not exactly satisfy size and IEEE traits, the related folding path is unavailable.
- Reinterpretation-based conversions depend on layout compatibility between host and evaluate scalar representations.
- Logical kinds are represented as `std::uint8_t` for all supported kinds, which is suitable for host-call plumbing but not a general statement about Fortran storage size.
- Quadmath and long-double behavior varies significantly by platform, so reverse mapping can differ across builds.

## Test and Build Signals
- This header is included by `host.cpp` and `intrinsics-library.cpp`, both part of `FortranEvaluate`.
- Compile-time `static_assert`s and template substitution failures are the main early warning for invalid mappings.
- Host-runtime folding tests for real/complex kinds 4, 8, 10, and 16 are the practical signal that mapping and conversion behavior is correct on a given platform.
