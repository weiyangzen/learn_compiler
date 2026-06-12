# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_algs.c

## Purpose
- Provides the small coordination layer that registers and unregisters Nitrox crypto algorithms as a unit.

## Important APIs/Data Structures
- `nitrox_crypto_register()` first registers skciphers, then AEADs, and unwinds skcipher registration if AEAD registration fails.
- `nitrox_crypto_unregister()` removes AEADs first and then skciphers.

## Control Flow
- Straight-line runtime logic with one failure-unwind path in `nitrox_crypto_register()`.

## Dependencies
- Depends on the declarations in `nitrox_common.h` and the actual implementations of `nitrox_register_skciphers()` and `nitrox_register_aeads()` elsewhere in the Nitrox subtree.

## Integration Points
- Called by the main Nitrox device lifecycle to expose or withdraw kernel crypto algorithms once the device is usable.
- Serves as the common registration entry point for both the AEAD code in this subset and the skcipher code outside it.

## Risks
- Registration order matters: if future algorithm families are added, this file becomes the central unwind point.
- It assumes skcipher unregister is always safe after partial registration success.

## Test/Build Signals
- Build signal: this file should link cleanly only if both AEAD and skcipher registration functions are present.
- Runtime signal: a successful driver bring-up should result in both Nitrox algorithm classes appearing; partial failures should not leave skciphers registered alone.
