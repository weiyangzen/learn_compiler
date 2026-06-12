# Research: sources/linux/drivers/gpu/drm/qxl/qxl_dev.h

## Purpose
This header is the in-kernel copy of the QXL/SPICE device protocol ABI. It defines image, drawing, cursor, ring, ROM, RAM, surface, release, and monitor configuration structures shared between the guest driver and the virtual device.

## Important APIs/data structures
- SPICE enums define image, bitmap, surface, clip, raster operation, brush, and cursor formats.
- QXL IDs, revisions, I/O port indices, interrupt bits, and ring sizes define device interface constants.
- `struct qxl_rom`, `struct qxl_ram_header`, and `struct qxl_ring_header` describe host-shared memory.
- `struct qxl_command`, `union qxl_release_info`, `struct qxl_drawable`, `struct qxl_surface_cmd`, `struct qxl_image`, and `struct qxl_monitors_config` are core command payloads.
- Packed layout is enforced with `#pragma pack(push, 1)`.

## Control flow
This file has no executable control flow. Runtime control emerges when other QXL files fill these structures, publish guest physical addresses in rings, and notify the host through I/O ports.

## Dependencies
The header depends only on Linux fixed-width integer types. Its consumers depend on exact binary layout matching the virtual hardware and SPICE protocol expectations.

## Integration points
Every listed QXL C file includes this protocol indirectly through `qxl_drv.h`. Command submission, monitor configuration, cursor updates, image upload, surface management, interrupt handling, and memory slot setup all use types from this file.

## Risks
Any field reorder, packing change, or constant mismatch can break guest-host ABI compatibility. Several structures are append-only compatibility records, so extension must preserve existing offsets. The `QXL_ROM_MAGIC` and `QXL_RAM_MAGIC` macros use string casts that assume little-endian interpretation by the surrounding protocol.

## Test/build signals
Compile success checks type availability. Runtime validation includes `qxl_check_device()` accepting the ROM magic, rings operating with the declared sizes, interrupts matching the mask, and monitor/image/surface commands being accepted by the host.
