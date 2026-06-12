# Research: sources/linux/lib/reed_solomon/encode_rs.c

## Purpose
This file is a data-width-independent Reed-Solomon encoder template included inside `encode_rs8()` and `encode_rs16()` wrappers. It computes parity symbols for a caller-provided data sequence.

## Important APIs/Data Structures
The template expects wrapper-scope variables `rsc`, `data`, `len`, `par`, and `invmsk`. It uses `struct rs_codec` fields `nn`, `nroots`, `alpha_to`, `index_of`, and `genpoly`. The parity buffer `par` is caller-owned and must be initialized before the call, usually to zero.

## Control Flow
The encoder computes padding from the code length and rejects out-of-range lengths with `-ERANGE`. For each data symbol, it computes a feedback term from the input symbol, inversion mask, and current first parity symbol. If feedback is nonzero, it XORs generator-polynomial contributions into the parity shift register. It shifts parity left with `memmove()` and writes the final parity slot from the feedback term or zero.

## Dependencies
The template depends on wrapper definitions from `reed_solomon.c`, `rs_modnn()`, kernel error codes, and standard memory movement. It is not compiled as a separate translation unit.

## Integration Points
`reed_solomon.c` includes this template for both 8-bit and 16-bit data wrappers when the corresponding config symbols are enabled. The Reed-Solomon test module uses `encode_rs16()` to generate codewords and to verify beyond-capacity decoder outputs.

## Risks
Callers must size and initialize `par` for `nroots` symbols. The data values are masked with `rs->nn`, so callers are responsible for passing symbols consistent with the configured symbol size. Because this is a template, variable name or type changes in wrappers directly affect compilation.

## Test/Build Signals
The RS selftest repeatedly encodes random codewords for multiple fields and pad lengths. Build success of `reed_solomon.o` confirms the template compiles under enabled encoder wrappers.

