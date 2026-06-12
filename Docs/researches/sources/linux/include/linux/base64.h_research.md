# Research: sources/linux/include/linux/base64.h

## Purpose
This header exposes a small kernel base64 encoder/decoder interface for standard RFC 4648, URL-safe RFC 4648, and IMAP-style RFC 3501 alphabets.

## Important APIs/Data Structures
`enum base64_variant` selects `BASE64_STD`, `BASE64_URLSAFE`, or `BASE64_IMAP`. `BASE64_CHARS(nbytes)` computes the encoded character budget for a byte count. The public functions are `base64_encode()` and `base64_decode()`, each accepting source, length, destination, padding policy, and variant.

## Control Flow
Callers choose a variant and whether padding is expected or emitted, size the destination using the macro or decode expectations, then call encode or decode. The implementation is outside this header; this file defines only the contract.

## Dependencies
It depends on `linux/types.h` for integer and boolean types plus `DIV_ROUND_UP` visibility through included kernel headers.

## Integration Points
Potential users include crypto filename encoding, network/auth token handling, configuration blobs, and kernel subsystems that need binary-to-text conversion without userspace helpers.

## Risks
Risks include insufficient output buffer sizing, padding mismatch, accepting the wrong alphabet variant, and signed length overflow in callers.

## Test/Build Signals
Tests should cover all three variants, padded and unpadded inputs, invalid characters, empty input, and buffer lengths matching `BASE64_CHARS()`.
