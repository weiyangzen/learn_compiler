# Research: sources/linux/drivers/net/arcnet/arc-rimi.c

## Purpose
This driver supports RIM I ARCnet cards that are entirely memory-mapped COM90xx-style devices. It requires explicit memory, IRQ, and node configuration because it cannot safely autoprobe the hardware.

## Important APIs/Data Structures
- `arcrimi_probe()` validates module/boot parameters and reserves a provisional memory mirror range.
- `arcrimi_found()` maps device memory, requests IRQ, discovers mirrored memory extent, fills ARCnet hardware callbacks, and registers the netdevice.
- Hardware callbacks implement command, status, interrupt mask, reset, and card-memory copy operations.
- Module parameters include `node`, `io`, `irq`, and `device`.

## Control Flow
Module init allocates an ARCnet netdevice, applies node/IRQ/memory parameters, normalizes IRQ 2 to 9, and probes. Probe rejects missing memory/IRQ/node, reserves memory, and calls found. Found maps memory, requests IRQ, uses test writes and mirror checks to determine the actual shared memory range, remaps that range, reads the station ID, and registers the device. Exit unregisters, unmaps, releases memory/IRQ, and frees the ARCnet device.

## Dependencies
The file depends on ARCnet core helpers, COM9026 register definitions, Linux MMIO mapping/resource APIs, interrupts, module parameters, and netdevice registration.

## Integration Points
The driver provides the hardware backend used by the ARCnet core: `arcnet_interrupt` handles IRQs, while core transmit/receive paths call the copy and register callbacks installed in `arcnet_local`.

## Risks
The driver cannot autoprobe and is marked effectively untested in help text, so incorrect parameters can map or reserve the wrong memory. Mirror detection probes adjacent memory regions and must release/reacquire resources carefully. Reset is unusual (`fake reset`) and device recovery depends on COM90xx behavior.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET_RIM_I`. Runtime signals include parameter validation messages, memory reservation/mapping failures, IRQ request failures, and the station-found registration log.
