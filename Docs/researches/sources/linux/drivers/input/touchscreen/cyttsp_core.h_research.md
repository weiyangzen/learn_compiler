# Research: sources/linux/drivers/input/touchscreen/cyttsp_core.h

## Purpose

This header defines the shared Cypress TrueTouch Standard Product Gen3 core ABI used by the transport drivers and `cyttsp_core.c`. It captures packed controller register layouts, the bus operation interface, device state, and exported probe/PM symbols.

## Important APIs/Data Structures

- `struct cyttsp_tch` is one packed touch record containing big-endian X/Y and 8-bit Z.
- `struct cyttsp_xydata` models the operational touch-data register block, including host mode, touch status, four touch records, tracking IDs, gesture bytes, and active distance.
- `struct cyttsp_sysinfo_data` models sysinfo registers for firmware/app versions and timing parameters.
- `struct cyttsp_bootloader_data` models bootloader status and version registers.
- `struct cyttsp_bus_ops` provides bus type plus read/write callbacks accepting a transfer buffer, 16-bit address, length, and data pointer.
- `struct cyttsp` is the core runtime object shared by bus drivers and the core.
- `cyttsp_probe()` and `cyttsp_pm_ops` are the cross-file integration points.

## Control Flow

The header itself has no executable flow, but it defines the data contract that enables the flow in the C files. Bus drivers allocate no core internals directly; they pass `struct cyttsp_bus_ops`, device, IRQ, and transfer-buffer size into `cyttsp_probe()`. The core then uses the packed register structures for bootloader reads, sysinfo reads, operational touch reports, and the flexible `xfer_buf[]` for bus-specific framing.

## Dependencies

- Kernel headers for device, types, module metadata, errors, and regulator consumer declarations.
- Transport implementations must include this header and provide callbacks matching `struct cyttsp_bus_ops`.
- The core assumes packed layout matches the hardware register map exactly.

## Integration Points

- `cyttsp_i2c.c` and `cyttsp_spi.c` depend on `struct cyttsp_bus_ops`, `cyttsp_probe()`, and `cyttsp_pm_ops`.
- `cyttsp_core.c` depends on all packed register layouts and `enum cyttsp_state`.
- Bus wrappers size `xfer_buf[]` according to their framing needs.

## Risks

- Any change to packed structure ordering or field width changes the hardware ABI.
- Bus callbacks share the caller-provided transfer buffer, so size calculations in transport drivers must match maximum read/write framing.
- `struct cyttsp` exposes many core fields to any includer, so accidental cross-layer manipulation would be easy if new code is added.

## Test/Build Signals

- Build signal: all cyttsp transport and core files must agree on this header's prototypes and structure definitions.
- ABI signal: successful bootloader/sysinfo/touch reads indirectly validate the packed layouts.
- Integration signal: I2C and SPI modules should compile against the same exported `cyttsp_probe()` and PM ops.
