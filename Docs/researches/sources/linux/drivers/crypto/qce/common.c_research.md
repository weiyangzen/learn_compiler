# Research: sources/linux/drivers/crypto/qce/common.c

## Purpose
Implements shared QCE hardware programming helpers. This file translates high-level algorithm flags and request contexts into register writes for v5 hardware across ahash, skcipher, and AEAD operations.

## Important APIs/Data Structures
- Low-level MMIO helpers: `qce_read()`, `qce_write()`, `qce_write_array()`, `qce_clear_array()`.
- Shared setup helpers:
  - `qce_config_reg()`
  - `qce_setup_config()`
  - `qce_crypto_go()`
  - `qce_auth_cfg()`
  - `qce_encr_cfg()`
- Per-family register programming:
  - `qce_setup_regs_ahash()`
  - `qce_setup_regs_skcipher()`
  - `qce_setup_regs_aead()`
- Shared exported helpers:
  - `qce_cpu_to_be32p_array()`
  - `qce_start()`
  - `qce_check_status()`
  - `qce_get_version()`

## Control Flow
- Algorithm-specific async handlers prepare request contexts and DMA SGs, then call `qce_start()`.
- `qce_start()` selects the correct setup routine based on `CRYPTO_ALG_TYPE_*`.
- Each setup routine:
  - clears/initializes global config and status;
  - writes keys, IVs/nonces, byte counters, and segment sizes;
  - sets auth and encryption config words from the flag macros;
  - switches the engine to little-endian result dumping where required;
  - launches processing through `qce_crypto_go()`.
- Completion handlers later use `qce_check_status()` and `qce_get_version()` to interpret hardware state.

## Dependencies
- Depends on `regs-v5.h`, the shared flag vocabulary from `common.h`, and per-family request-context headers.
- Uses crypto hash constants for standard IVs and scatterwalk-endian conversion helpers.

## Integration Points
- Called by all three algorithm families after DMA preparation.
- Encodes hardware-specific requirements such as XTS IV byte reversal, CCM nonce layout, counter masks, and result-dump enablement.
- `core.c` relies on `qce_get_version()` during probe and `qce_check_status()` during completion.

## Risks
- This file is the single point where flag combinations become hardware register values; subtle mistakes produce incorrect but plausibly successful crypto.
- It mixes big-endian key/IV formatting with little-endian result mode, so byte-order assumptions are easy to break.
- AEAD setup has especially dense conditional logic around auth placement and CCM decrypt lengths.

## Test/Build Signals
- Cross-family runtime success depends heavily on this file; failures typically surface as wrong digests/tags/IVs rather than build errors.
- The minor-version gate in `core.c` exists because some hardware revisions have alignment constraints this programming model does not support.
