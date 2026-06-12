# Research: sources/linux/drivers/mtd/hyperbus/rpc-if.c

## Purpose
This platform driver adapts the Renesas RPC-IF memory controller to the HyperBus core for HyperFlash devices. It prepares RPC-IF operations for HyperBus read/write transactions and registers a mapped HyperFlash device.

## Important APIs/Data Structures
- `struct rpcif_hyperbus` combines `struct rpcif`, `hyperbus_ctlr`, and `hyperbus_device`.
- `rpcif_op_tmpl` defines HyperBus DDR, 8-bit command/address/data bus settings.
- Operation preparation helpers: `rpcif_hb_prepare_read()` and `rpcif_hb_prepare_write()`.
- HyperBus callbacks: `rpcif_hb_read16()`, `rpcif_hb_write16()`, and `rpcif_hb_copy_from()`.
- `rpcif_hb_ops` exposes those callbacks to `hyperbus-core.c`.

## Control Flow
Probe allocates state, initializes software RPC-IF state from the parent device, enables runtime PM on the RPC device, initializes hardware in HyperBus mode, points the HyperBus map at the RPC direct map window, fills controller/device fields, obtains the first child node from the parent, and calls `hyperbus_register_device()`. Single-word operations prepare a manual RPC-IF transfer and execute it. Bulk reads prepare the operation and use `rpcif_dirmap_read()`. Remove unregisters HyperBus and disables runtime PM.

## Dependencies
- Renesas RPC-IF core API from `<memory/renesas-rpc-if.h>`.
- HyperBus core and MTD framework.
- Platform device ID `"rpc-if-hyperflash"` and a parent OF node with a HyperFlash child.
- Runtime PM.

## Integration Points
- Registered as a platform driver and identified by platform ID table rather than an OF table in this file.
- Uses the parent RPC-IF device for hardware access and the parent OF child for HyperFlash description.
- Exports the flash to MTD through the shared HyperBus core and CFI probe.

## Risks
- Probe obtains a child node with `of_get_next_child()` but remove does not release it, unlike the AM654 driver.
- Only `copy_from` is implemented for bulk access; bulk writes rely on map fallback or word writes.
- Runtime PM is manually enabled/disabled and must remain balanced around probe failures.
- Correct address shifting (`addr >> 1`) is essential for HyperBus word addressing.

## Test/Build Signals
- Probe failure can occur in RPC software init, hardware init, or HyperBus registration.
- Successful registration depends on the HyperBus child compatible accepted by `hyperbus-core.c`.
- Build requires `CONFIG_RPCIF_HYPERBUS`, `RENESAS_RPCIF`, and the HyperBus core.
