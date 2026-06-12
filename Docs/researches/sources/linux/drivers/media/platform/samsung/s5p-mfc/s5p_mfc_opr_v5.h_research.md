# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.h

## Purpose
`s5p_mfc_opr_v5.h` declares the MFC v5 hardware operation provider and enumerates the v5 shared-memory layout used for host/firmware parameter exchange.

## Important APIs/Data Structures
- `enum MFC_SHM_OFS` assigns byte offsets for decoded status, frame tags, picture timing, crop info, encoder parameter changes, metadata, DPB allocation sizes, format IDs, flush commands, rate-control updates, debug history, hierarchical QP, and frame-packing SEI fields.
- `s5p_mfc_init_hw_ops_v5()` returns the v5 `struct s5p_mfc_hw_ops` implementation.

## Control Flow
The header has no executable flow. Runtime code in `s5p_mfc_opr_v5.c` uses the enum offsets to read and write the shared memory buffer associated with each MFC context.

## Dependencies
It includes `s5p_mfc_common.h` and `s5p_mfc_opr.h`, tying the v5 provider to common device/context structures and the shared hardware ops table definition.

## Integration Points
`s5p_mfc_opr.c` calls `s5p_mfc_init_hw_ops_v5()` when the device is not v6+. The enum offsets are used by v5 encoder/decoder setup and result readers to communicate with firmware through `ctx->shm`.

## Risks
The shared-memory enum is a firmware ABI. Any incorrect offset, typo-preserved symbol, or reused field can break parameter exchange without compile-time detection. Comments mark fields as decoder, encoder, or common; using a field in the wrong context can return stale firmware data.

## Test/Build Signals
Build verifies the provider declaration. Runtime validation requires v5 firmware command sequences that exercise shared-memory fields: crop reporting, sequence headers, rate-control updates, DPB sizes, metadata, and frame-packing SEI.
