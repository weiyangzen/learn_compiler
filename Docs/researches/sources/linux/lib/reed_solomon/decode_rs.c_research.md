# Research: sources/linux/lib/reed_solomon/decode_rs.c

## Purpose
This file is a data-width-independent Reed-Solomon decoder template included inside `decode_rs8()` and `decode_rs16()` wrappers. It computes or consumes syndromes, locates errors and erasures, validates corrections, and either applies them in place or returns correction masks.

## Important APIs/Data Structures
The template expects wrapper-scope variables matching the `decode_rs8/16` signature: `rsc`, `data`, `par`, `len`, `s`, `no_eras`, `eras_pos`, `invmsk`, and `corr`. It uses `struct rs_codec` tables `alpha_to`, `index_of`, `fcr`, `prim`, `iprim`, `nroots`, and `nn`, plus per-control decode buffers inside `rsc->buffers` indexed by `RS_DECODE_*`.

## Control Flow
The decoder validates padding, optionally computes syndromes over data and parity, converts syndromes to index form, and returns zero on a clean codeword. It initializes the erasure locator polynomial, runs Berlekamp-Massey to derive the error-plus-erasure locator, computes its degree, performs Chien search to find roots and locations, builds the evaluator polynomial omega, computes correction magnitudes, verifies that the correction pattern reproduces the syndrome, then either fills `corr`/`eras_pos` or mutates `data` and `par`.

## Dependencies
The file is not standalone C; it depends on definitions and wrappers from `reed_solomon.c`, including `RS_DECODE_*` buffer indexes and `rs_modnn()`. It uses `memset`, `memmove`, `memcpy`, `min`, `BUG_ON`, and `-EBADMSG`.

## Integration Points
`reed_solomon.c` includes this template in `decode_rs8()` and `decode_rs16()` under configuration guards. Hardware drivers that can compute syndromes may pass `s` directly and avoid data/parity syndrome calculation.

## Risks
`rsc->buffers` are reused scratch storage, so callers must serialize decoder invocations for a given `struct rs_control`. The `BUG_ON()` for invalid padding makes bad caller length parameters fatal in kernel context. Incorrect erasure positions or syndrome form can produce `-EBADMSG` or wrong correction attempts. The correction-buffer interface requires `corr` and `eras_pos` to be interpreted together.

## Test/Build Signals
`test_rslib.c` exercises in-place decode, caller-provided syndrome decode, and correction-buffer decode across many RS parameter sets, including beyond-capacity behavior. Successful wrapper builds confirm template variables match the included code.

