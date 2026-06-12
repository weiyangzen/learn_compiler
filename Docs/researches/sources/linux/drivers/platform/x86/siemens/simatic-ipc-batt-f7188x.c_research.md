# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc-batt-f7188x.c

## Purpose
This Siemens SIMATIC IPC battery frontend supplies GPIO lookup tables for platforms using Nuvoton/F7188x GPIO plus related Intel GPIO meter lines. It selects a table based on SIMATIC devmode and uses the shared battery core for hwmon behavior.

## Important APIs/Data Structures
Three lookup tables cover `SIMATIC_IPC_DEVICE_227G`, `SIMATIC_IPC_DEVICE_BX_39A`, and `SIMATIC_IPC_DEVICE_BX_59A`. `batt_lookup_table` stores the selected table for remove. The tables map empty, low, and optional meter GPIOs from `gpio-f7188x-*`, `INTC1020:01`, or `INTC1056:00`.

## Control Flow
Probe reads `struct simatic_ipc_platform` from platform data, selects a lookup table based on `devmode`, and calls `simatic_ipc_batt_probe()`. Unsupported modes return `-ENODEV`. Remove calls the shared remove helper with the selected table.

## Dependencies
The file depends on GPIO machine/consumer APIs, platform-device support, SIMATIC IPC platform data, and the shared battery-core exports. It declares soft dependencies on `simatic-ipc-batt`, `gpio_f7188x`, Elkhart Lake pinctrl, and Alder Lake pinctrl.

## Integration Points
`simatic-ipc.c` creates this frontend for IPC227G, BX-39A, and BX-59A battery modes. The shared core adds the chosen lookup table and exposes hwmon battery state.

## Risks
`batt_lookup_table` is global, matching the assumption of one active device. Wrong devmode or platform data prevents table selection. GPIO naming is tied to provider driver instance names, and optional meter GPIO presence changes core behavior.

## Test/Build Signals
Build requires `SIEMENS_SIMATIC_IPC_BATT_F7188X` plus declared GPIO/pinctrl dependencies. Runtime signals include selecting the expected table for devmode, resolving GPIO descriptors, and exposing hwmon battery readings.
