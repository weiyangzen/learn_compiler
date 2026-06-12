# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc-batt.c

## Purpose
This is the shared Siemens SIMATIC IPC CMOS battery monitoring implementation. It exposes the battery state as a hwmon voltage input and supports both GPIO-based state detection and a legacy I/O-port path for IPC227E devices.

## Important APIs/Data Structures
The global `priv` state stores the device mode, cached current state, up to three GPIO descriptors, and last update timestamp. Battery levels are encoded as millivolt-like values: full `3000`, critical `2750`, empty `0`. Exported APIs `simatic_ipc_batt_probe()` and `simatic_ipc_batt_remove()` are used by GPIO-table frontend modules.

## Control Flow
`simatic_ipc_batt_probe()` reads platform data, adds a GPIO lookup table for GPIO-backed modes, obtains empty/low/meter GPIOs, or skips GPIO setup for IPC227E. It then registers a hwmon device and performs an initial read to warn about aging batteries. Reads are cached for 24 hours; on refresh, GPIO mode optionally enables the meter GPIO, waits 150 ms, reads empty/low inputs, then disables the meter. IO mode requests port `0x404d`, reads status bits 7 and 6, and releases the region.

## Dependencies
The file depends on platform data from SIMATIC IPC, GPIO consumer/machine APIs, hwmon, raw I/O port access, jiffies/time helpers, and exported symbol linkage for frontend modules.

## Integration Points
Frontend modules supply board-specific GPIO lookup tables. The core driver registers `in_input` and `in_lcrit` hwmon attributes. `simatic-ipc.c` creates platform devices with devmode values that select GPIO or IO handling.

## Risks
`priv` is global, so the implementation assumes only one SIMATIC battery device is active. The 24-hour cache means state changes are not immediately visible through hwmon. `simatic_ipc_batt_remove(pdev, NULL)` calls `gpiod_remove_lookup_table(NULL)` in the IO-only wrapper path, which relies on that call path being harmless or unused. GPIO polarity and meter enable initial state differ by devmode and are critical for correct readings.

## Test/Build Signals
Build requires `SIEMENS_SIMATIC_IPC_BATT` and `HWMON`. Runtime evidence includes hwmon device registration, one initial read/warning, correct `in_input` values for full/critical/empty states, and successful GPIO lookup-table cleanup in variant modules.
