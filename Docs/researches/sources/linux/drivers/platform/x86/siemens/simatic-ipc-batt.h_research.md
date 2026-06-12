# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc-batt.h

## Purpose
This header declares the shared probe/remove entry points used by Siemens SIMATIC IPC CMOS battery frontend drivers. It lets SoC-specific modules provide GPIO lookup tables while delegating common hwmon and battery-state logic to `simatic-ipc-batt.c`.

## Important APIs/Data Structures
The declared APIs are `simatic_ipc_batt_probe(struct platform_device *pdev, struct gpiod_lookup_table *table)` and `simatic_ipc_batt_remove(struct platform_device *pdev, struct gpiod_lookup_table *table)`.

## Control Flow
There is no runtime control flow in the header. Frontend drivers call the probe function from their platform-driver probe callbacks and call remove from their remove callbacks.

## Dependencies
The prototypes require platform-device and GPIO lookup table types to be visible through included headers in the C files that include this header.

## Integration Points
Apollo Lake, Elkhart Lake, and F7188x battery frontend modules include this header and use the exported symbols from the core battery module.

## Risks
The header does not itself include `platform_device` or `gpiod_lookup_table` declarations, so includers must include the relevant kernel headers first. ABI changes here require synchronized updates to all battery frontends.

## Test/Build Signals
Build validation comes from compiling all Siemens battery frontend modules against the shared core. Link validation confirms that exported symbols from `simatic-ipc-batt.c` resolve.
