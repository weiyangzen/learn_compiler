# Research: sources/linux/drivers/crypto/geode-aes.h

## Purpose
This header defines the Geode LX AES hardware register map, control/status bit masks, operation timeout constant, and per-transform context structure used by the Geode AES driver.

## Important APIs/Data Structures
- Mode/direction flags: `AES_MODE_ECB`, `AES_MODE_CBC`, `AES_DIR_DECRYPT`, and `AES_DIR_ENCRYPT`.
- Control register bits: `AES_CTRL_START`, `AES_CTRL_ENCRYPT`, `AES_CTRL_WRKEY`, `AES_CTRL_DCA`, `AES_CTRL_SCA`, and `AES_CTRL_CBC`.
- Interrupt/status definitions: `AES_INTRA_PENDING`, `AES_INTRB_PENDING`, `AES_INTR_PENDING`, and `AES_INTR_MASK`.
- Register offsets: `AES_CTRLA_REG`, `AES_INTR_REG`, `AES_SOURCEA_REG`, `AES_DSTA_REG`, `AES_LENA_REG`, `AES_WRITEKEY0_REG`, and `AES_WRITEIV0_REG`.
- `AES_OP_TIMEOUT`: polling bound used to detect hung operations.
- `struct geode_aes_tfm_ctx`: stores the active key, fallback cipher/skcipher union, and selected key length.

## Control Flow
- The header provides no executable flow, but the register offsets and control bits directly drive the sequence used in `geode-aes.c`: program addresses/length, optionally load IV, write key, start operation, poll interrupt register, then clear completion.
- `struct geode_aes_tfm_ctx.keylen` gates whether the runtime path uses hardware or software fallback.

## Dependencies
- Consumed by `geode-aes.c`.
- Depends on AES key size constants supplied by the crypto headers included in the C file.

## Integration Points
- Defines the hardware-facing contract used by the Geode driver's MMIO access helpers.
- The fallback union in `struct geode_aes_tfm_ctx` supports both the legacy `cipher` API and the `skcipher` API from one shared context definition.

## Risks
- Register and bit definitions must exactly match the Geode LX hardware; any drift would make the MMIO driver unusable.
- The shared context union assumes the caller knows whether it is in cipher or skcipher mode; misuse would corrupt fallback state interpretation.
- Timeout policy is defined here but enforced in the C file through a fatal `BUG_ON`, so this constant indirectly influences crash behavior.

## Test/Build Signals
- Build signal: this header is small but mandatory for `geode-aes.c` to compile and interpret the hardware correctly.
- Runtime signal: correct values are indirectly validated by successful probe, completion polling, and proper IV/key programming.
- There are no direct tests in the header; failures appear as timeouts, bad ciphertext/plaintext, or driver probe issues.
