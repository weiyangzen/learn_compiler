# Research: sources/linux/lib/crypto/arm64/aes-ce.S

## Purpose

This file instantiates the shared arm64 AES mode implementation for the Crypto Extension backend. It supplies CE-specific macros and includes `aes-modes.S` to generate public `ce_aes_*` mode functions.

## Important APIs/Data Structures

`AES_FUNC_START(func)` and `AES_FUNC_END(func)` prefix generated symbols with `ce_`. The generated functions include ECB, CBC, CBC-CTS, CTR, XCTR, XTS, ESSIV-CBC, and MAC update variants. CE-specific helpers use AES instructions and set `MAX_STRIDE` to 5 for parallel block processing.

## Control Flow

The file defines encryption/decryption primitives and tweak helper macros, then includes `aes-modes.S`. At assembly preprocessing time, the shared mode bodies expand into CE-prefixed functions that encrypt batches of blocks, process feedback or counters, and handle tail cases according to each mode.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, ARMv8 AES instructions, and the shared local include `aes-modes.S`. Callers must ensure AES hardware and SIMD use are available.

## Integration Points

`sources/linux/lib/crypto/arm64/aes.h` exports the `ce_aes_*` symbols in the `CRYPTO_INTERNAL` namespace and dispatches CBC-MAC to `ce_aes_mac_update()` when AES CE is present.

## Risks

Because this file reuses a shared mode template, macro mismatches can affect every generated mode. Counter/tweak endian handling and CTS tail logic are particularly sensitive.

## Test and Build Signals

Signals include successful assembly of all CE-prefixed symbols, AES mode known-answer tests for ECB/CBC/CTR/XTS/CTS/ESSIV, and runtime tests that validate no CE path is entered when `may_use_simd()` is false.
