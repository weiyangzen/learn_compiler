# Research: sources/linux/crypto/aegis128-neon-inner.c

## Purpose
This file contains the ARM/ARM64 NEON implementation of the AEGIS-128 core state machine. It is the performance-critical vector backend that performs state updates, encryption, decryption, and final tag calculation, using hardware AES instructions when available and a software-emulated AES round fallback when necessary.

## Important APIs / Data Structures
- `struct aegis128_state` stores five `uint8x16_t` vector registers.
- `aegis128_load_state_neon()` and `aegis128_save_state_neon()` marshal the opaque byte-state representation.
- `aegis_aes_round()` is the central primitive; it either issues `aese`/`aesmc` instruction pairs or emulates the round with lookup/shuffle logic.
- `aegis128_update_neon()` advances the five-register state.
- Exported entry points:
  - `crypto_aegis128_init_neon()`
  - `crypto_aegis128_update_neon()`
  - `crypto_aegis128_encrypt_chunk_neon()`
  - `crypto_aegis128_decrypt_chunk_neon()`
  - `crypto_aegis128_final_neon()`
- `permute[]` encodes the shuffle tables used for partial-block handling and tag truncation.

## Control Flow
- Initialization loads constants, key, and IV into vector registers, optionally preloads the AES S-box for the software-emulated ARM64 fallback, runs the prescribed 10 mixing rounds, and saves the resulting state.
- Update and chunk operations always begin by loading the opaque state and preloading the S-box when needed.
- The encrypt/decrypt loops process full 16-byte blocks directly with vector operations. If a tail remains, the code uses shuffle tables to construct or extract the partial block without overrunning the buffer.
- `crypto_aegis128_final_neon()` folds associated-data and ciphertext lengths into the state, executes seven final update rounds, XORs all five state registers, and either writes the tag or returns a comparison result for tag verification.
- On ARM32, compatibility helper implementations for `vqtbl1q_u8`, `vqtbx1q_u8`, and `vminvq_s8` provide the functionality missing from the ISA intrinsics.

## Dependencies
- Depends on architecture NEON headers and inline assembly.
- Uses the external `aegis128_have_aes_insn` runtime flag from `aegis128-neon.c`.
- Uses the generic AES S-box table when hardware AES instructions are unavailable on ARM64.
- Published through `aegis-neon.h`.

## Integration Points
- Called only inside SIMD-critical sections established by `aegis128-neon.c`.
- Serves as the implementation of the SIMD hooks consumed by `aegis128-core.c`.
- Build integration is architecture-specific and uses special compiler flags from the crypto Makefile.

## Risks
- This file is highly toolchain- and architecture-sensitive; inline assembly pairing and fixed-register assumptions are central to its performance and correctness.
- The software AES-round fallback on ARM64 is much more complex than the hardware-instruction path and has a larger bug surface.
- Partial-block handling uses nontrivial shuffle masks; off-by-one mistakes would corrupt ciphertext or tags.
- The opaque byte-state layout must remain exactly compatible with the wrapper/core code.

## Test / Build Signals
- Compiled only for ARM/ARM64 builds that include AEGIS-128 SIMD support.
- The Makefile’s special CFLAGS and `-isystem` inclusion for `<arm_neon.h>` are direct build signals for this file.
- Existence of both hardware-AES and software-fallback code paths means capability-matrix testing is important.
