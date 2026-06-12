# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_markup_constants.h

## Purpose
This header centralizes the literal format strings and buffer-size limits used by the markup-based offline symbolizer path.

## Important APIs/Data Structures
- `kFormatDemangle` and `kFormatDemangleMax`: wrap symbol names as markup tokens for deferred demangling.
- `kFormatFunction`, `kFormatData`, and `kFormatFrame`: encode PC, global/data, and backtrace frame records.
- `kFormatModule` and `kFormatMmap`: encode module identity and memory-map context records.
- `FORMAT_DUMPFILE`: macro form used for dump-trigger markup.

## Control Flow
- There is no runtime logic; the constants define the serialization contract consumed by the markup printer and symbolizer implementations.
- Buffer-size constants provide upper bounds for static stack buffers in the corresponding `.cpp` files.

## Dependencies
- Depends only on `sanitizer_internal_defs.h` for `uptr`.
- Semantically tied to the external symbolizer markup specification referenced in comments.

## Integration Points
- Used by `sanitizer_symbolizer_markup.cpp` and `sanitizer_symbolizer_markup_fuchsia.cpp`.
- Indirectly shapes any downstream post-processor that parses sanitizer markup logs.

## Risks
- Any change to these literal strings is a wire-format change and would break compatibility with existing markup parsers.
- `kFormatDemangleMax` is explicitly arbitrary, so unexpectedly long names could still be truncated before emission.

## Test/Build Signals
- The header’s value is in consistency rather than executable behavior; build-time success confirms all markup producers use the same token definitions.
- The spec references in comments are the main maintenance signal for keeping emitted markup aligned with external tooling.
