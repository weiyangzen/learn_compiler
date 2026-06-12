# Research: sources/linux/lib/crypto/arm64/aes-neon.S

## Purpose

This file instantiates the shared arm64 AES mode template for the NEON software backend. It is used when ASIMD is available but the AES Crypto Extension is not used for these mode operations.

## Important APIs/Data Structures

`AES_FUNC_START(func)` and `AES_FUNC_END(func)` generate symbols prefixed with `neon_`. The resulting API surface mirrors the CE backend: ECB, CBC, CBC-CTS, CTR, XCTR, XTS, ESSIV-CBC, and MAC update functions. The file supplies NEON-specific block transform and XTS helper macros.

## Control Flow

After defining NEON AES round/mode helpers and backend-specific tail/tweak macros, it includes `aes-modes.S`. The included template expands into complete `neon_aes_*` public functions that operate over block batches and mode-specific feedback/counter state.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, NEON/ASIMD support, and the local `aes-modes.S` template. Callers must wrap entry in a valid SIMD section.

## Integration Points

`sources/linux/lib/crypto/arm64/aes.h` exports the generated `neon_aes_*` functions and uses `neon_aes_mac_update()` for CBC-MAC when ASIMD is present but AES CE is not.

## Risks

Template macro compatibility is the main risk. Software NEON AES must match the same expanded key format and mode semantics as the CE backend, including CTS and XTS corner cases.

## Test and Build Signals

Signals include successful arm64 NEON assembly, AES mode known-answer tests on ASIMD-only systems or forced fallback, and parity with CE/generic mode implementations for in-place and partial-block cases.
