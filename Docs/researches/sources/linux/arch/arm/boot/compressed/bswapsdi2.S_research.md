# Research: sources/linux/arch/arm/boot/compressed/bswapsdi2.S

## Purpose
This file imports the generic ARM byte-swap helpers required by the decompressor build for 32-bit and 64-bit swap support.

## Important APIs/data structures
- It includes `../../lib/bswapsdi2.S`, which provides `__bswapsi2` and `__bswapdi2`.

## Control flow
- No local logic exists; this is an include wrapper only.

## Dependencies
- Depends on the generic ARM library helper implementation.

## Integration points
- Satisfies libgcc-style byte-swap helper references inside decompressor-linked code.

## Risks
- Local risk is negligible; any behavior changes come from the included generic helper.

## Test/build signals
- Successful decompressor linkage without missing byte-swap helpers is the key build signal.
