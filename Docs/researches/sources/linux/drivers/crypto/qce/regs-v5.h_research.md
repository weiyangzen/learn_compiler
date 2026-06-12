# Research: sources/linux/drivers/crypto/qce/regs-v5.h

## Purpose
Defines the Qualcomm Crypto Engine v5 register map and bitfield macros used to program hash, cipher, and AEAD operations in the shared QCE register-setup code.

## Important APIs/Data Structures
- Register offsets for:
  - global control/status/version (`REG_VERSION`, `REG_STATUS`, `REG_GOPROC`, `REG_CONFIG`)
  - encryption segments and IV/key registers
  - authentication segments, IV, nonce, byte count, expected MAC, and keys
- Bitfield macros for:
  - version parsing (`CORE_MAJOR_REV_MASK`, etc.)
  - status/error decoding (`MAC_FAILED_SHIFT`, `OPERATION_DONE_SHIFT`, etc.)
  - config programming (`REQ_SIZE_SHIFT`, `PIPE_SET_SELECT_SHIFT`, interrupt masks, endianness)
  - auth config (`AUTH_*`)
  - encryption config (`ENCR_*`)
  - go bits (`GO_SHIFT`, `RESULTS_DUMP_SHIFT`)
  - engine availability reporting (`SHA_SEL_SHIFT`, `BAM_PIPE_SETS_MASK`, etc.)

## Control Flow
- `common.c` uses these definitions to synthesize `REG_CONFIG`, `REG_AUTH_SEG_CFG`, and `REG_ENCR_SEG_CFG` values from high-level flags.
- `core.c` uses version fields to reject unsupported minor revisions.
- Completion code interprets error and MAC-failure bits through the status masks defined here.

## Dependencies
- Header-only; includes `<linux/bitops.h>` for `BIT`/`GENMASK`.
- Consumed directly by `common.c` and transitively by all algorithm families.

## Integration Points
- This is the low-level hardware contract for QCE v5.x compatible strings handled in `core.c`.
- The register layout underpins all skcipher, ahash, and AEAD programming paths.

## Risks
- Any incorrect bit definition causes silent misprogramming of crypto mode or status interpretation.
- The header includes both global and algorithm-specific fields, so maintenance errors can affect multiple algorithm families at once.

## Test/Build Signals
- Header correctness is indirectly validated by successful execution of all QCE algorithm families.
- Probe version parsing and status/error handling are the first places where mismatched macros would surface.
