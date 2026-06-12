# Research: sources/linux/drivers/media/platform/ti/vpe/vpdma.h

## Purpose

`vpdma.h` is the public internal header for TI VPDMA helper users. It defines the VPDMA data objects, format enumerations, descriptor-list constants, channel identifiers, descriptor flags, ADB helpers, and exported helper prototypes used by the VPE and VIP drivers.

## Important APIs/Data Structures

- `struct vpdma_buf` tracks a CPU buffer, DMA address, size, and mapped state for descriptor lists, firmware payloads, scaler coefficients, and MMR ADB payloads.
- `struct vpdma_desc_list` combines a descriptor buffer, current append pointer, and VPDMA list type.
- `struct vpdma_data` stores the VPDMA register base, platform device, synchronization lock, hardware-list allocation table, per-list private pointers, and firmware-loaded callback.
- `struct vpdma_data_format` describes VPDMA format type, hardware data type, and bit depth.
- Format enums define YUV, RGB, raw, and misc data-format indices used to index the exported format tables.
- `enum vpdma_channel` gives symbolic channel names for VPE input/output, motion-vector, and RGB/YUV output clients.
- ADB helpers `struct vpdma_adb_hdr`, `ADB_ADDR()`, `MMR_ADB_ADDR()`, and `VPDMA_SET_MMR_ADB_HDR()` build configuration-descriptor payload headers for memory-mapped register blocks.
- Function prototypes expose descriptor buffer management, list submission, descriptor generation, hardware-list allocation, IRQ control, client configuration, register dumps, creation, and firmware loading.

## Control Flow

- A driver prepares a `struct vpdma_data`, calls `vpdma_create()` or `vpdma_load_firmware()`, and waits for its callback before final hardware registration.
- Descriptor clients allocate `struct vpdma_desc_list`, append descriptors with the builder helpers, map the list buffer, and submit it to a hardware list number.
- Capture clients can allocate hardware list IDs with `vpdma_hwlist_alloc()` and use the private pointer to map IRQ completions back to driver state.
- Cleanup flows through `vpdma_list_cleanup()` with an array of channel numbers to abort.

## Dependencies

- Kernel DMA address and platform device types.
- V4L2 rectangle types for data descriptor geometry.
- `vpdma_priv.h` supplies the descriptor structs and bitfield encoders consumed by the implementation, while this header supplies the API surface.
- Users such as `vip.c` and `vpe.c` must provide valid device DMA masks before mapping descriptor buffers.

## Integration Points

- `vip.h` embeds `struct vpdma_data`, `struct vpdma_buf`, `struct vpdma_desc_list`, and `struct vpdma_dtd` pointers in VIP state objects.
- `vpe.c` and `vip.c` use the format tables to translate V4L2 formats into VPDMA descriptors.
- Scaler and CSC configuration uses `vpdma_add_cfd_block()` and `vpdma_add_cfd_adb()` with ADB headers created by `VPDMA_SET_MMR_ADB_HDR()`.
- IRQ integration is explicit: callers enable list-complete bits, clear list status, and query masks/stats through this API.

## Risks

- Callers are responsible for matching map/unmap and free operations; freeing a mapped `vpdma_buf` triggers a warning and can indicate DMA lifetime bugs.
- `VPDMA_DESC_ALIGN`, `VPDMA_STRIDE_ALIGN`, and `VPDMA_MAX_STRIDE` are hard constraints. Format or selection code that ignores them can produce rejected buffers or bad DMA.
- The API uses raw hardware list numbers and raw channel numbers in several paths, so out-of-range values can corrupt unrelated hardware state unless callers validate them.
- `VPDMA_SET_MMR_ADB_HDR()` derives payload word counts from a named struct member; struct layout changes must preserve the corresponding register arrays.
- The exported format arrays are indexed by enums, so enum/table ordering must remain synchronized.

## Test/Build Signals

- Build signal: both VPE and VIP should compile against this header without duplicate declarations or missing descriptor types.
- Runtime signal: descriptor-list submission and list-complete IRQs validate `struct vpdma_desc_list` layout and hardware list APIs.
- Format signal: exercising YUV, RGB, raw, and motion-vector paths validates the exported format tables and per-plane depth calculations.
- Firmware signal: `vpdma_load_firmware()` completion should invoke the driver callback and allow video device registration to proceed.
