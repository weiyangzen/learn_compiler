# Research: sources/linux/lib/net_utils.c

## Purpose
This file implements a small network utility for parsing textual MAC addresses into six-byte binary form.

## Important APIs/Data Structures
The exported API is `mac_pton(const char *s, u8 *mac)`. Inputs are a string expected in colon-separated hexadecimal octet form and an output buffer of at least six bytes.

## Control Flow
The parser loops over six octets, validates two hexadecimal characters per octet with `hex_to_bin`, combines nibbles into a byte, and checks colon separators between octets. It returns true only if all bytes parse and separators are correct.

## Dependencies
It depends on kernel byte types, hex conversion helpers, and export support. The source includes the required networking/string helper headers in its full context.

## Integration Points
`mac_pton` is exported for kernel code that accepts user-provided or configuration MAC address strings. It complements formatting helpers that print MAC addresses.

## Risks
The function accepts exactly the expected form; malformed separators, short strings, or invalid hex characters return false. Callers must provide a valid output buffer and handle failure without using partial output.

## Test/Build Signals
No direct test is listed. Useful validation includes valid lowercase/uppercase hex strings, invalid characters, missing separators, extra text, and boundary-length strings.
