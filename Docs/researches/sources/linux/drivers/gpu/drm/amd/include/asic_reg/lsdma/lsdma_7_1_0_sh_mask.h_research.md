# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_sh_mask.h

## Purpose

This header defines the field shifts and masks for the LSDMA 7.1.0 PIO register set in address block `lsdma0_lsdma0dec`. It is generated register metadata used to compose PIO command/control writes and decode PIO status. It contains no functions or runtime state.

## Important APIs/data structures

The exported API is the standard AMD generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro pattern.

Key field groups:

- `LSDMA_PIO_STATUS` exposes `CMD_IN_FIFO`, `CMD_PROCESSING`, detailed error bits for invalid address, zero count, DRAM ECC, SRAM ECC, write/read return NACKs, request drop, FIFO empty/full, and `PIO_IDLE`.
- `LSDMA_PIO_SRC_ADDR_LO`, `LSDMA_PIO_SRC_ADDR_HI`, `LSDMA_PIO_DST_ADDR_LO`, and `LSDMA_PIO_DST_ADDR_HI` expose full 32-bit halves of source and destination addresses.
- `LSDMA_PIO_CONTROL` exposes `VMID`, destination controls (`DST_GPA`, `DST_SYS`, `DST_GCC`, `DST_SNOOP`, `DST_REUSE_HINT`, `DST_COMP_EN`) and source controls (`SRC_GPA`, `SRC_SYS`, `SRC_SNOOP`, `SRC_REUSE_HINT`, `SRC_COMP_EN`).
- `LSDMA_PIO_COMMAND` exposes a 26-bit `COUNT`, `RAW_WAIT`, and `CONSTANT_FILL`.
- `LSDMA_PIO_CONSTFILL_DATA` exposes the full 32-bit fill data field.

## Control flow

The header has no executable control flow. The implied PIO workflow is driven by consumers:

1. Use the address fields to write source and destination addresses.
2. Use `LSDMA_PIO_CONTROL` masks to select VMID and memory/cache/coherency properties.
3. Use `LSDMA_PIO_COMMAND__COUNT_MASK` and command flag masks to submit a transfer or constant-fill operation.
4. Poll `LSDMA_PIO_STATUS` by decoding FIFO occupancy, command-processing count, idle state, and error bits.

Multi-bit fields such as `CMD_IN_FIFO`, `CMD_PROCESSING`, `VMID`, reuse hints, and command `COUNT` require extraction after masking and shifting. Error and idle fields are single-bit status flags.

## Dependencies

The file depends only on the preprocessor and its include guard `_lsdma_7_1_0_SH_MASK_HEADER`. It is designed to be used with `lsdma_7_1_0_offset.h`, which provides the actual register offsets, and AMDGPU helper macros for read-modify-write operations.

## Integration points

The macros integrate into LSDMA 7.1.0 PIO setup and status paths. The companion offset file maps these field definitions to registers at `regLSDMA_PIO_*` offsets. Driver code should use these masks for all field composition instead of hard-coded bit constants, because the file is ASIC-version-specific.

The PIO status error fields are integration points for diagnostics and fault handling: invalid address and zero count indicate driver input validation issues, ECC/NACK/request-drop bits point to memory fabric or protection failures, and FIFO/idle bits support command-liveness polling.

## Risks

The `COUNT` field is limited by `0x03FFFFFFL`; higher-level code must split or reject larger transfers. `RAW_WAIT` and `CONSTANT_FILL` occupy high bits of the command register, so code must avoid mixing an unmasked count with command flags. Source and destination GPA/system/snoop/reuse/compression fields can change memory routing and coherency behavior; incorrect settings may cause data corruption or faults even if the command is syntactically valid.

Status fields include both counters and booleans. Treating `CMD_PROCESSING` or `CMD_IN_FIFO` as a single-bit value would lose queue-depth information. Conversely, error flags should be checked individually so diagnostics do not collapse distinct ECC, NACK, and request-drop causes.

## Test/build signals

Compile coverage comes from AMDGPU code including this generated header with the matching offset header. Runtime signals include successful PIO copy and constant-fill commands, correct polling of `PIO_IDLE`, no unexpected error bits for valid transfers, expected invalid-address or zero-count errors for negative tests, and correct decoding of FIFO occupancy under multiple queued PIO commands.

Static validation should compare the masks and shifts with the AMD register database for LSDMA 7.1.0 and confirm that field definitions match the offsets in `lsdma_7_1_0_offset.h`.
