# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_flags.cpp

## Purpose

`xray_fdr_flags.cpp` implements storage and parser registration for XRay Flight Data Recorder mode flags.

## Important APIs and Data Structures

The global `FDRFlags xray_fdr_flags_dont_use_directly` is exposed through `fdrFlags()`. `FDRFlags::setDefaults()` initializes fields from `xray_fdr_flags.inc`. `registerXRayFDRFlags()` registers each field with a sanitizer `FlagParser`. `useCompilerDefinedFDRFlags()` returns stringified `XRAY_FDR_OPTIONS` when supplied at compile time.

## Control Flow

FDR initialization constructs a local `FDRFlags`, sets defaults, parses compiler and environment strings, applies runtime options, and then copies the result into the global flags object.

## Dependencies

It depends on sanitizer common utilities, flag parsing, libc stringification helpers, `xray_defs.h`, and the macro list in `xray_fdr_flags.inc`.

## Integration Points

`xray_fdr_logging.cpp` uses these APIs during `fdrLoggingInit()` to configure buffer size, buffer count, flush behavior, grace period, and short-function filtering threshold.

## Risks

Macro-list registration means field names, defaults, and parser registrations must stay in lockstep. Compile-time option strings are parsed before environment and explicit options, so ordering changes would alter user-visible precedence.

## Test and Build Signals

Signals include flag parser tests or mode initialization tests with `XRAY_FDR_OPTIONS`, compiler-defined `XRAY_FDR_OPTIONS`, explicit config strings passed to `__xray_log_init_mode`, and defaults matching `xray_fdr_flags.inc`.
