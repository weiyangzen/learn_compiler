# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interface_posix.inc

## Purpose
This include file lists sanitizer common interface symbols that are available only on POSIX systems.

## Important APIs/data structures
It contains weak interface entries for symbolizer operations: `__sanitizer_symbolize_code`, `__sanitizer_symbolize_data`, `__sanitizer_symbolize_frame`, `__sanitizer_symbolize_demangle`, `__sanitizer_symbolize_flush`, `__sanitizer_symbolize_set_demangle`, and `__sanitizer_symbolize_set_inline_frames`.

## Control flow
The file has no executable control flow; including code supplies `INTERFACE_WEAK_FUNCTION` to generate declarations, exports, or registration code.

## Dependencies
It depends on a POSIX-only inclusion context and the macro definition for `INTERFACE_WEAK_FUNCTION`.

## Integration points
The POSIX sanitizer runtime export machinery includes this file alongside the common interface manifest so external symbolizer clients can call weak sanitizer symbolization hooks where supported.

## Risks
Incorrectly including these symbols on non-POSIX platforms can expose unsupported ABI. Omitting one can break consumers that expect the POSIX symbolizer extension surface.

## Test/build signals
Signals include POSIX runtime link tests, exported-symbol checks, and symbolizer API tests that verify weak symbols are present but overrideable.
