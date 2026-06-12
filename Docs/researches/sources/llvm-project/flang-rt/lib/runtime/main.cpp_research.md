# Research: sources/llvm-project/flang-rt/lib/runtime/main.cpp

## Purpose
`main.cpp` provides the runtime entry points called at Fortran program startup and for the byteswap command-line option. It configures the process execution environment, resets floating-point exception/rounding state, and conditionally registers GPU/offload I/O RPC handlers.

## Important APIs/Data Structures
- `RTNAME(ProgramStart)(int, const char **, const char **, const EnvironmentDefaultList *)`: initializes runtime process state.
- `RTNAME(ByteswapOption)()`: applies the global byte-conversion override.
- `ConfigureFloatingPoint()`: local helper that clears all floating-point exceptions and sets round-to-nearest.
- `Fortran::runtime::executionEnvironment`: global environment object storing argv/env/defaults and conversion mode.
- `Fortran::runtime::Convert::Unknown` and `Convert::Swap`: conversion-state enum values.

## Control Flow
`ProgramStart` calls `executionEnvironment.Configure(...)`, then `ConfigureFloatingPoint()`. If `FLANG_RT_HAS_RPC_SERVER` is enabled, it registers offload I/O handlers via `io::RegisterRPCHandlers()`. It deliberately does not eagerly initialize ordinary I/O so Fortran runtime I/O can still work when linked into a non-Fortran `main`.

`ByteswapOption` checks whether the conversion mode is still `Unknown`; if so, it sets it to `Swap`. Existing environment-driven conversion settings are preserved because environment variables take precedence over command-line options.

## Dependencies
The file depends on `flang/Runtime/main.h`, `io-api-gpu.h`, `environment.h`, and `terminator.h`, plus `<cfenv>`, `<cstdio>`, and `<cstdlib>`. The floating-point calls account for platforms where `feclearexcept`/`fesetround` are macros rather than `std::` functions.

## Integration Points
These entry points are part of the C ABI surfaced through `RTNAME`. Compiler-generated or driver-provided startup code calls `ProgramStart`; option parsing calls `ByteswapOption`. Offload builds integrate through the conditional RPC registration.

## Risks
Startup ordering is sensitive: environment configuration must precede conversion choices and I/O use. Floating-point support differs across C libraries, so the macro checks are important. Conversion precedence can regress if `ByteswapOption` overwrites a non-unknown environment value.

## Test/Build Signals
Build signals include host builds with and without `FLANG_RT_HAS_RPC_SERVER` and platforms where `<cfenv>` exposes macro forms. Runtime tests should verify argv/env propagation, floating-point default rounding, and byte-swap precedence against environment settings.
