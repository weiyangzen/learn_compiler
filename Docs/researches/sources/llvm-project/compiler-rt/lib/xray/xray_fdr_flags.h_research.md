# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_flags.h

## Purpose

`xray_fdr_flags.h` declares the typed flag container and accessors for FDR-mode runtime configuration.

## Important APIs and Data Structures

`struct FDRFlags` is generated from `xray_fdr_flags.inc` using the `XRAY_FLAG` macro. The header declares `setDefaults()`, `xray_fdr_flags_dont_use_directly`, `registerXRayFDRFlags()`, `useCompilerDefinedFDRFlags()`, and the inline `fdrFlags()` accessor.

## Control Flow

There is no standalone runtime flow in the header. FDR logging obtains `fdrFlags()` after initialization and reads fields on hot and control paths.

## Dependencies

It depends on sanitizer flag parser and internal definitions plus the included `.inc` file for the authoritative field list.

## Integration Points

`xray_fdr_logging.cpp` consumes this header to parse and read FDR options. `xray_fdr_flags.cpp` supplies the definitions.

## Risks

Because the struct is macro-generated, any invalid type or default in the `.inc` file breaks both declaration and parser registration. Direct use of the global object is discouraged by name but not technically prevented.

## Test and Build Signals

Signals include successful compilation of every `XRAY_FLAG` expansion, correct parser registration for all fields, and FDR initialization observing expected defaults when no options are provided.
