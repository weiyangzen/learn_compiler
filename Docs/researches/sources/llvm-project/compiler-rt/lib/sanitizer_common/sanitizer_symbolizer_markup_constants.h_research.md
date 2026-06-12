# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_markup_constants.h

## Purpose
Centralizes the string formats and buffer-size limits used by sanitizer symbolizer markup output. This keeps the markup vocabulary consistent between generic and Fuchsia-specific implementations.

## Important APIs and Data Structures
The file defines `kFormatDemangle`, `kFormatFunction`, `kFormatData`, `kFormatFrame`, `kFormatModule`, `kFormatMmap`, and `FORMAT_DUMPFILE`. It also defines `kFormatDemangleMax` and `kFormatFunctionMax` for fixed stack buffers used by demangle and PC placeholder generation.

## Control Flow
There is no executable control flow. Consumers pass these constants to `InternalScopedString::AppendF` or `internal_snprintf` to produce symbolizer markup records.

## Dependencies
It includes `sanitizer_internal_defs.h` for `uptr` and lives in namespace `__sanitizer`. The format strings assume C printf-style formatting and pointer rendering compatible with sanitizer internal formatting utilities.

## Integration Points
`sanitizer_symbolizer_markup.cpp` and `sanitizer_symbolizer_markup_fuchsia.cpp` use these constants for PC, data, demangle, frame, module, and mmap output. External post-processing tools consume the resulting markup according to the LLVM/Fuchsia symbolizer markup format.

## Risks
Any format-string change is externally visible and can break log post-processors. Buffer constants must remain large enough for supported pointer and symbol strings; truncation would produce invalid or misleading markup. `FORMAT_DUMPFILE` is a macro rather than a constexpr, so users must treat it as a preprocessor-level constant.

## Test and Build Signals
Compilation checks ensure format constants are visible to both generic and Fuchsia code. Runtime tests should compare emitted markup records to expected strings and run them through a markup symbolizer post-processor.
