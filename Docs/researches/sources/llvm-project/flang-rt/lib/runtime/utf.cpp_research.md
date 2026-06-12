# Research: sources/llvm-project/flang-rt/lib/runtime/utf.cpp

## Purpose
Implements UTF-8 helper data and conversions for the flang runtime. It supplies first-byte classification, previous-codepoint byte counting, UTF-8 decoding, and UTF-8 encoding for runtime character and I/O paths.

## Important APIs/data structures
The main data object is `UTF8FirstByteTable[256]`, omitted when `FLANG_RUNTIME_NO_GLOBAL_VAR_DEFS` is set. Public functions are `MeasurePreviousUTF8Bytes`, `DecodeUTF8`, and `EncodeUTF8`. The table maps a first byte to encoded length, including legacy five-, six-, and seven-byte forms, and zero for invalid first bytes.

## Control flow
`MeasurePreviousUTF8Bytes` scans backward from an end pointer until it finds a byte that is not a UTF-8 continuation byte or reaches the caller's limit. `DecodeUTF8` uses `MeasureUTF8Bytes` from the header, validates continuation bytes, accumulates payload bits, and returns `nullopt` on malformed or oversized encodings. `EncodeUTF8` writes one to seven bytes according to the input code value.

## Dependencies
Includes only `flang-rt/runtime/utf.h`; that header provides declarations, `MeasureUTF8Bytes`, optional support, offload annotations, and integer types.

## Integration points
Used by runtime character and external I/O code that must translate between byte streams and UCS values, including UTF-8 external-file handling.

## Risks
The implementation accepts non-minimal encodings and encodes values beyond modern Unicode scalar range. That may be intentional Fortran runtime compatibility, but callers must not assume strict Unicode validation.

## Test/build signals
External I/O tests include UTF-8 and UCS cases. Conditional global definitions and offload annotation groups should be checked in host, device, and no-global-definition builds.
