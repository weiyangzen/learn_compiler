# Research: sources/llvm-project/flang-rt/lib/runtime/iso_fortran_env_impl.cpp

## Purpose
`iso_fortran_env_impl.cpp` provides linkable C++ definitions for constants from Flang's `iso_fortran_env_impl` module. It replaces a Fortran source dependency in the runtime build while preserving the module variable ABI expected by compiled Fortran code.

## Important APIs/Data Structures
- `FORTRAN_NAMED_CONST(name)`: constructs mangled module symbol names such as `_QMiso_fortran_env_implECint32`.
- Compile-time helpers `Merge`, `IntDigits`, `UintDigits`, and `RealDigits`.
- Exported `extern "C"` constants for selected, safe, and validated integer, unsigned, logical, and real kinds.
- Exported builtin-kind arrays: `__builtin_integer_kinds`, `__builtin_logical_kinds`, and target-filtered `__builtin_real_kinds`.

## Control Flow
All values are computed as `constexpr` constants. Integer, unsigned, and logical kinds are selected, converted to safe fallback kinds where needed, then validated by digit count. Real kinds are selected according to target macros such as `HAS_FLOAT80`, `HAS_LDBL128`, and `FLANG_RT_SUPPORTS_REAL16`, then validated against precision. The final block exports those constants with Flang module-variable mangling.

## Dependencies
The file depends on `float128.h`, `float80.h`, and `type-kinds.h` for target floating-point capability and kind lists. It uses `<cstdint>` for fixed-width integer constants.

## Integration Points
Compiled code and module consumers link against the exported `_QMiso_fortran_env_implEC...` symbols. The values must stay synchronized with the Fortran module source that produces the `.mod` file during compiler builds.

## Risks
ABI symbol names are hand-constructed; naming drift breaks linking. Target macro combinations can expose inconsistent real-kind availability if they diverge from the compiler front-end. The fallback values are safe for `digits()` calls but must not mask unsupported kind semantics.

## Test/Build Signals
Builds should validate all target macro combinations for float80, long double 128, and runtime REAL16 support. Tests should compare `iso_fortran_env` kind constants from compiled Fortran against these linked values.
