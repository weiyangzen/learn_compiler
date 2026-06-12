# Research: sources/llvm-project/flang/include/flang/Support/LangOptions.def

## Purpose
Provides the macro database for `LangOptions` bitfields and enum-backed options. It lets `LangOptions.h` generate storage and accessors consistently.

## Important APIs/Data Structures
Defines `LANGOPT` and `ENUM_LANGOPT` entries for FP contract mode, signed overflow behavior, GPU library availability, fast-math flags, OpenMP version/device/GPU/USM/debug assumptions, SIMD-only mode, reallocation behavior, real MOD optimization, and vscale bounds.

## Control Flow
The file is included under user-defined macros. It emits different declarations depending on whether the includer is generating bitfields, enum storage, or accessors.

## Dependencies
No direct includes. It requires the including file to define `LANGOPT`; `ENUM_LANGOPT` falls back to `LANGOPT` if not provided.

## Integration Points
Included by `LangOptions.h` to define `LangOptionsBase` fields and enum accessors. Frontend and lowering option propagation depend on these option names.

## Risks
Bit widths must fit possible values, especially OpenMP version/debug and vscale fields. Adding an option requires updating any initialization and command-line mapping code outside this file.

## Test/Build Signals
Build failures occur if macros are not defined or option names collide. Behavioral tests should verify frontend flags correctly populate generated `LangOptions` fields.
