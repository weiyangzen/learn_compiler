# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_mfx_commands.h

## Purpose
This header defines media fixed-function command encodings for MFX wait and crypto key exchange operations.

## Important APIs/data structures
- `MFX_CMD_SUBTYPE`, `MFX_CMD_OPCODE`, and `MFX_CMD_SUB_OPCODE` encode media command header fields.
- `MFX_FLAGS_AND_LEN` and `XE_MFX_INSTR()` construct media command headers with length fields.
- `MFX_WAIT`, `MFX_WAIT_DW0_PXP_SYNC_CONTROL_FLAG`, and `MFX_WAIT_DW0_MFX_SYNC_CONTROL_FLAG` define wait command behavior.
- `CRYPTO_KEY_EXCHANGE` defines the crypto key exchange command.

## Control flow
There is no runtime control flow. Media command emitters use the macros to write command dwords into media batches.

## Dependencies
It includes `instructions/xe_instr_defs.h`.

## Integration points
Media and protected-content command paths use these definitions for synchronization and key exchange.

## Risks
Protected-content and media synchronization commands are sensitive to exact bit placement. Incorrect wait flags can break PXP or media synchronization, and malformed crypto commands can fail protected playback setup.

## Test/build signals
Build coverage is media command emission. Runtime signals include media batch execution, successful PXP/media sync waits, and crypto key exchange tests passing where supported.
