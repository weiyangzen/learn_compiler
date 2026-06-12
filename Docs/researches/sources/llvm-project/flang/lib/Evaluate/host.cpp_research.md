# Research: sources/llvm-project/flang/lib/Evaluate/host.cpp

## Purpose
`host.cpp` implements `HostFloatingPointEnvironment`, the RAII-like support used when compile-time folding calls host runtime math functions. It configures the host floating-point environment to approximate the target's rounding and subnormal behavior, captures floating-point failures, reports them through `FoldingContext`, and restores the original host state.

## Important APIs and Data Structures
- `HostFloatingPointEnvironment::SetUpHostFloatingPointEnvironment(FoldingContext&)` saves the original environment, clears `errno`, configures exception handling, adjusts subnormal flushing controls where supported, and sets host rounding.
- `HostFloatingPointEnvironment::CheckAndRestoreFloatingPointEnvironment(FoldingContext&)` converts host exception flags and `errno` into Flang `RealFlag` diagnostics, restores the saved environment, and resets `errno`.
- Private state from `host.h` includes `originalFenv_`, x86 `originalMxcsr`, `flags_`, `hasSubnormalFlushingHardwareControl_`, and `hardwareFlagsAreReliable_`.

## Control Flow
Setup starts by calling `feholdexcept()` and `fegetenv()`. Architecture-specific branches then configure x86 MXCSR flush-to-zero/denormals-are-zero bits or AArch64 FPCR/control bits when libc exposes them. Clang builds mark hardware flags unreliable because optimization of library code can perturb exception flags. The method then installs the adjusted environment and maps target rounding modes to `fesetround()`, warning when `TiesAwayFromZero` must fall back to `FE_TONEAREST`.

Restore captures `errno`, tests hardware floating exceptions when reliable, falls back to `EDOM`/`ERANGE` when no flags were set, emits real-flag warnings, restores the saved `fenv_t`, restores x86 MXCSR when applicable, and clears `errno`.

## Dependencies
- `host.h` for the class declaration and evaluate type support.
- `flang/Common/idioms.h` for fatal error handling.
- LLVM `Errno` utilities for portable error strings.
- C floating environment and errno APIs: `<cfenv>`, `feholdexcept`, `fesetenv`, `fetestexcept`, `fesetround`.
- x86 `<xmmintrin.h>` when building on `__x86_64__`.

## Integration Points
- `intrinsics-library.cpp` uses this class around host libm, complex, quadmath, or pgmath calls.
- `FoldingContext::targetCharacteristics()` supplies subnormal flushing and rounding-mode policy.
- `FoldingContext::RealFlagWarnings()` receives flags such as invalid argument, divide-by-zero, overflow, underflow, and inexact.

## Risks
- Host behavior may not match the target for rounding modes, exception flags, or subnormal flushing, especially on unsupported architectures or C libraries.
- `TiesAwayFromZero` is not represented by standard `fesetround()`, so folding can only warn and approximate.
- `ERANGE` cannot distinguish overflow from underflow, so the file maps it to overflow when no hardware flags are available.
- The class mutates process/thread floating-point state and `errno`; missed restoration would affect later folds.

## Test and Build Signals
- Built into `FortranEvaluate` through `lib/Evaluate/CMakeLists.txt`.
- Compile-time signals vary by host architecture and compiler macros such as `__x86_64__`, `__aarch64__`, `__GNU_LIBRARY__`, `__BIONIC__`, and `__clang__`.
- Runtime folding tests should exercise libm domain errors, overflow, underflow/subnormal behavior, inexact reporting, and requested rounding modes.
