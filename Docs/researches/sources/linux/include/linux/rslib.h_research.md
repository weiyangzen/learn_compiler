# Research: sources/linux/include/linux/rslib.h

## Purpose
This header declares the generic Reed-Solomon encoder/decoder library interface.

## Important APIs/Data Structures
`struct rs_codec` stores field geometry, lookup tables, generator polynomial, root parameters, optional non-canonical field function, use count, and list node. `struct rs_control` references a codec and scratch buffers. APIs include `encode_rs8()`, `decode_rs8()`, `encode_rs16()`, `decode_rs16()` when configured, `init_rs_gfp()`, inline `init_rs()`, `init_rs_non_canonical()`, `free_rs()`, and `rs_modnn()`.

## Control Flow
Clients initialize an RS control object for a symbol size and field polynomial, run encode/decode on data/parity buffers, then free the control. `rs_modnn()` performs optimized reduction in Galois-field arithmetic and is used by codec internals or users needing matching arithmetic.

## Dependencies
The header depends on kernel integer types, GFP allocation flags, and list infrastructure used by `struct rs_codec`. Encode/decode prototypes are gated by Reed-Solomon encoder/decoder config symbols.

## Integration Points
MTD, storage, communication, or ECC users can share codec instances through this library instead of duplicating Reed-Solomon tables. Non-canonical initialization supports devices with custom Galois-field mapping.

## Risks
Invalid field parameters can produce unusable codecs or incorrect ECC. Buffer lengths and parity arrays must match `nroots` and symbol width. Config-gated encode/decode functions may be absent if consumers do not select the right options.

## Test/Build Signals
Build with 8-bit and 16-bit encoder/decoder configs. Runtime tests should include known-codeword encode/decode vectors, erasure positions, correction counts, non-canonical field generation, and init/free lifetime checks.
