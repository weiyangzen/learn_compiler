# Research: sources/llvm-project/flang/lib/Evaluate/intrinsics-library.cpp

## Purpose
`intrinsics-library.cpp` builds the host-runtime folding registry for scalar numeric intrinsics. It maps Fortran intrinsic names and dynamic types to host library functions, wraps those functions with evaluate-to-host conversions, manages floating-point environment side effects, validates known domain restrictions, and provides `GetHostRuntimeWrapper()` for folding code.

## Important APIs and Data Structures
- `TypeVector` and `TypeVectorStorage` provide constexpr argument-type lists comparable with runtime `std::vector<DynamicType>`.
- `HostRuntimeFunction` stores an intrinsic key, result type, argument type vector, and folder function pointer.
- `FuncTypeAnalyzer` derives Fortran `DynamicType` metadata from a host function pointer signature.
- `ApplyHostFunctionHelper()` is the core wrapper that extracts scalar constants, configures `HostFloatingPointEnvironment`, calls the host function, flushes subnormals when required, converts the result back, and returns a constant expression.
- `FolderFactory` builds constexpr `HostRuntimeFunction` entries from function pointers.
- `HostRuntimeLibrary<HostT, LibraryVersion>` specializations define sorted static maps for libm, libm extensions, quadmath, AIX complex libm, Windows Bessel functions, and optional pgmath variants.
- `ArgumentVerifier` and the verifier functions encode pre-call domain checks for intrinsics such as `acos`, `asin`, `atan2`, Bessel Y, `gamma`, `log`, `log10`, `log_gamma`, and `mod`.
- `GetHostRuntimeWrapper(name, resultType, argTypes)` is the exported lookup and wrapper-construction entry point.

## Control Flow
Lookup first searches for an exact result and argument type match. If Flang is linked with pgmath, precise pgmath is preferred, then standard libm and libm extensions are searched. If exact lookup fails, `BiggerType()` promotes unsupported smaller or x87-like floating types to a host-foldable wider type, adds conversion folds around the host call, and converts the result back to the requested type.

When a wrapper is invoked, arguments are assumed to be scalar constants of the registered types. The host floating-point environment is set up, arguments are converted through `host::CastFortranToHost()`, optional software subnormal flushing is applied when hardware control is unavailable, the host function is called, and the result is converted back with `host::CastHostToFortran()`. Hardware or synthesized flags are reported through the folding context during environment restoration. If a domain verifier exists and fails, the host call still runs in a local message buffer so detailed verifier diagnostics are not drowned by lower-level floating-point warnings.

## Dependencies
- `flang/Evaluate/intrinsics-library.h` declares `HostRuntimeWrapper` and `GetHostRuntimeWrapper()`.
- `fold-implementation.h` supplies `Fold()` and conversion helpers used by widened fallback wrappers.
- `host.h` supplies host/Fortran type mappings, casts, and floating-point environment management.
- Common utilities provide `ErfcScaled`, static multimap verification, float80/float128 feature macros, and fatal/assert helpers.
- Standard `<cmath>`, `<complex>`, and optional quadmath or pgmath declarations provide the actual runtime functions.

## Integration Points
- `fold-real.cpp`, `fold-complex.cpp`, and generic folding helpers query `GetHostRuntimeWrapper()` for intrinsic folding.
- CMake build configuration controls optional `LINK_WITH_LIBPGMATH` and `HAS_QUADMATHLIB` paths.
- `HostRuntimeFunction` maps are verified sorted at compile time by `StaticMultimapView::Verify()`.
- Folding diagnostics and target behavior flow through `FoldingContext` and `TargetCharacteristics`.

## Risks
- Host libm behavior is not guaranteed to match the target runtime exactly for all rounding modes, exceptional cases, complex branch cuts, or subnormal handling.
- Availability and signatures vary by platform: POSIX Bessel functions, AIX complex entry points, Windows `_j0`-style functions, quadmath, and pgmath all have conditional paths.
- The wrappers assume scalar constant arguments of the expected dynamic types; callers that bypass the intended lookup contract can hit `CHECK`s or `.value()` failures.
- Widened fallback folding can introduce conversion diagnostics or results that differ from a native target operation.
- Static maps must remain sorted by key for `StaticMultimapView` lookups and compile-time verification.

## Test and Build Signals
- Built as part of `FortranEvaluate`; optional paths are signaled by CMake detection of pgmath and quadmath.
- Compile-time `static_assert(map.Verify())` checks sorted runtime maps.
- Runtime tests should cover exact and widened lookups; real and complex elementary functions; Bessel functions on supported platforms; quad precision when enabled; pgmath preference when linked; verifier diagnostics for invalid domains; floating-point flags; and subnormal flushing behavior.
