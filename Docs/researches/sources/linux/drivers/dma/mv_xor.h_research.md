# Research: sources/linux/drivers/dma/mv_xor.h

## Purpose
This header defines the Marvell XOR engine’s register map, descriptor format, constants, and internal driver data structures shared by `mv_xor.c`.

## Important APIs/data structures
- Core constants:
  - descriptor pool sizing: `MV_XOR_POOL_SIZE`, `MV_XOR_SLOT_SIZE`
  - channel/transfer bounds: `MV_XOR_MAX_CHANNELS`, `MV_XOR_MIN_BYTE_COUNT`, `MV_XOR_MAX_BYTE_COUNT`
  - operation modes and descriptor command bits such as `XOR_OPERATION_MODE_*`, `XOR_DESC_OPERATION_*`, `XOR_DESC_DMA_OWNED`
- Register accessor macros for low and high MMIO blocks:
  - `XOR_CURR_DESC`, `XOR_NEXT_DESC`, `XOR_CONFIG`, `XOR_ACTIVATION`, `XOR_INTR_CAUSE`, `XOR_INTR_MASK`, `XOR_ERROR_CAUSE`, `XOR_ERROR_ADDR`
  - MBUS window helpers such as `WINDOW_BASE`, `WINDOW_SIZE`, `WINDOW_BAR_ENABLE`
- `struct mv_xor_device`: controller-level state including MMIO bases, clock, channel pointers, XOR type, and cached MBUS window ranges.
- `struct mv_xor_chan`: channel-level state, descriptor lists, DMA pool metadata, public dmaengine objects, dummy buffers, suspend state, and parent pointer.
- `struct mv_xor_desc_slot`: software descriptor slot with async-tx metadata and link fields.
- `struct mv_xor_desc`: 64-byte hardware descriptor format with endianness-specific layout.
- Helper macros `mv_phy_src_idx`, `to_mv_sw_desc`, and `mv_hw_desc_slot_idx`.

## Control flow
- This header does not execute control flow itself, but it shapes the runtime flow in `mv_xor.c` by:
  - defining the register offsets used for submission, status polling, interrupt clearing, and MBUS setup
  - specifying the descriptor format that tasklet cleanup and prep routines inspect/update
  - encoding endian-sensitive source-index handling through `mv_phy_src_idx()`

## Dependencies
- Linux types, MMIO, dmaengine, and interrupt headers.
- The surrounding driver implementation in `mv_xor.c`.

## Integration points
- Provides the contract between the Marvell XOR driver implementation and the hardware register layout.
- Encodes both little-endian and big-endian descriptor layouts, allowing the C file to use a single logical API when programming sources.
- Exposes the internal shape of `mv_xor_chan` and `mv_xor_device`, which means code changes in `mv_xor.c` are tightly coupled to this header.

## Risks
- The endianness-dependent `struct mv_xor_desc` layout is critical; any mismatch with actual hardware byte swapping would corrupt descriptors.
- Many operational invariants are only captured by macros and comments here, such as descriptor size, slot addressing, and minimum transfer size.
- Because this is an internal header with concrete struct definitions, accidental external reuse would create strong coupling to driver-private implementation details.

## Test/build signals
- Successful compilation of `mv_xor.c` depends on these definitions matching the implementation.
- Endianness-specific build coverage is especially important because the header conditionally changes both descriptor layout and source indexing.
