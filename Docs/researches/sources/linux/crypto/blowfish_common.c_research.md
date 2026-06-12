# Research: sources/linux/crypto/blowfish_common.c

## Purpose
Provides the shared Blowfish key schedule and core block-encryption primitive used by C and assembly implementations, separating common algorithm state preparation from mode-specific wrappers.

## Important APIs/Data Structures
- Static initialization tables `bf_pbox[]` and `bf_sbox[]`.
- `encrypt_block()`: internal 64-bit block encryption on native `u32` words.
- `blowfish_setkey()`: exported key-schedule routine filling `struct bf_ctx`.
- `struct bf_ctx` comes from `crypto/blowfish.h` and holds expanded P/S boxes.

## Control Flow
`blowfish_setkey()` initializes the runtime S-boxes and P-boxes from the fixed tables, XORs the caller’s key stream through the P-array in 32-bit chunks, then repeatedly encrypts an all-zero block to derive the final subkeys. It first rewrites the 18-entry P-array in pairs, then walks the four 256-entry S-box regions in pairs, each time feeding the previous encrypted block back into the schedule as specified by Blowfish.

`encrypt_block()` contains the round function expansion shared by key setup. It uses the runtime P/S arrays from the context and performs the unrolled 16 Feistel rounds without worrying about byte order; higher-level wrappers handle external input/output endianness.

## Dependencies
- `struct bf_ctx` definition from the Blowfish header.
- Basic Crypto API tfm context access for storing expanded state.

## Integration Points
- Exports `blowfish_setkey()` for `blowfish_generic.c` and any alternate implementation that wants the common scheduler.
- Serves as algorithm infrastructure rather than a complete registered cipher on its own.

## Risks
- Weak-key checking is intentionally skipped, matching the comment’s design choice.
- The scheduler assumes a nonzero valid key length from higher layers; length validation is performed by the registered algorithm wrapper, not here.
- Large static S-box material increases code/data footprint.

## Test/Build Signals
- No module init/registration beyond exporting `blowfish_setkey()`.
- Successful linkage and use by registered Blowfish algorithms is the practical build signal.
