# Research: sources/linux/drivers/mtd/hyperbus/hyperbus-core.c

## Purpose
This file implements the shared HyperBus-to-MTD bridge. It converts controller-provided HyperBus operations into `map_info` callbacks, probes HyperFlash with the CFI map driver, and registers the resulting MTD device.

## Important APIs/Data Structures
- `map_to_hbdev()` converts a map back to its `hyperbus_device`.
- Map callbacks: `hyperbus_read16()`, `hyperbus_write16()`, `hyperbus_copy_from()`, and `hyperbus_copy_to()`.
- Public APIs: `hyperbus_register_device()` and `hyperbus_unregister_device()`.
- Uses `hyperbus_ctlr`, `hyperbus_ops`, `hyperbus_device`, and `map_info` from the HyperBus/MTD map interfaces.

## Control Flow
Registration validates required fields, requires the child node to be compatible with `"cypress,hyperflash"`, initializes a 16-bit map, installs callbacks for operations supplied by the controller, optionally calibrates once per controller, probes the map with `do_map_probe("cfi_probe")`, sets parent/OF metadata, and registers the MTD. Unregister removes the MTD and destroys the map.

## Dependencies
- MTD map and CFI probing infrastructure.
- OF compatible matching.
- Controller drivers that provide mapped memory and optional read/write/copy/calibration hooks.

## Integration Points
- Exported symbols are used by `hbmc-am654.c` and `rpc-if.c`.
- Bridges HyperBus controller drivers to generic CFI/MTD code rather than implementing flash command sets itself.
- The child node's OF data is attached to the MTD for partition parsing.

## Risks
- Only `"cypress,hyperflash"` children are accepted, so compatible strings must match exactly.
- Calibration returns are inverted relative to common `0 == success` conventions: a false return is treated as failure.
- Missing controller callbacks fall back to whatever `simple_map_init()` provided, which may not suit all controllers.

## Test/Build Signals
- Failed compatible checks, CFI probe failures, and MTD registration failures are logged.
- Linkage of exported symbols validates Makefile/Kconfig integration.
- Successful use produces a registered CFI-backed MTD under the controller device.
