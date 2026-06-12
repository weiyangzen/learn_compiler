# Research: sources/gcc/libsanitizer/hwasan/hwasan_tag_mismatch_aarch64.S

## Purpose
Implements the AArch64 low-level fault path that bridges compiler-emitted `__hwasan_check_*` memory-access checks into C++ reporting. It finalizes short-granule validation, snapshots general registers, and calls back into the runtime for full unwind/report handling.

## Important APIs/data structures
Exports two entry points: `__hwasan_tag_mismatch` for older instrumented binaries that still need runtime short-tag verification, and `__hwasan_tag_mismatch_v2` for newer binaries that already did the short-tag logic inline. The critical implicit data structure is the shared stack frame layout between compiler-generated check thunks and this routine; `ReportRegisters` in C++ consumes that saved frame later.

## Control flow
`__hwasan_tag_mismatch` first computes the accessed granule end position, rereads the shadow byte, and if it represents a short granule, loads the inline tag from the granule tail for a final compatibility check. If the tags actually match, it restores `x0`, `x1`, and `sp` and returns to resume execution. Otherwise control falls into the mismatch path, which sets unwind metadata, stores `x2-x28` into the preallocated stack area, passes `sp` as the saved frame pointer in `x2`, and calls `__hwasan_tag_mismatch4`. That helper is not expected to return normally.

## Dependencies
Depends on compiler backend code generation described in the comments (`AArch64AsmPrinter::EmitHwasanMemaccessSymbols()`), sanitizer assembly macros, and the C++ runtime entry `__hwasan_tag_mismatch4`. The file is only built on AArch64.

## Integration points
This is the architecture ABI contract between compiler instrumentation and `hwasan_report.cpp`. The saved frame layout is documented here and consumed by `ReportRegisters`. The split between `v1` and `v2` symbols also acts as a runtime compatibility boundary for older versus newer instrumented binaries.

## Risks
The file is extremely fragile because it shares a frame with backend-generated thunks. Offsets, preserved-register assumptions, BTI metadata, or the meaning of the encoded access-info register must stay synchronized with the compiler backend and C++ reporter. A mismatch here yields unusable stack unwinds or incorrect resumed execution on false-positive short-granule paths.

## Test/build signals
AArch64-only guards and the explicit frame-layout commentary are strong maintenance signals. Compatibility with older binaries is preserved by the separate `__hwasan_tag_mismatch` entry, while newer runtimes expose `_v2` for strict symbol-version coupling. There are no standalone tests in this file; correct linkage with `__hwasan_tag_mismatch4` is the key build signal.
