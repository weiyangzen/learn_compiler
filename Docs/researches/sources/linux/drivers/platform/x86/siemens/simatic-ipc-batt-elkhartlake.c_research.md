# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc-batt-elkhartlake.c

## Purpose
This Siemens SIMATIC IPC battery frontend supplies Elkhart Lake GPIO mappings for BX-21A CMOS battery monitoring and delegates common battery state reporting to the shared SIMATIC battery core.

## Important APIs/Data Structures
`simatic_ipc_batt_gpio_table_bx_21a` maps empty and low inputs from `INTC1020:04` and the meter GPIO from `INTC1020:01`. The module registers a simple platform driver named by `KBUILD_MODNAME`.

## Control Flow
Probe passes the BX-21A lookup table to `simatic_ipc_batt_probe()`. Remove removes the same table through `simatic_ipc_batt_remove()`.

## Dependencies
The file depends on GPIO lookup-table APIs, platform devices, and the shared `simatic-ipc-batt` exported functions. It declares a soft dependency on `simatic-ipc-batt` and `elkhartlake-pinctrl`.

## Integration Points
The central SIMATIC IPC driver selects this frontend when battery mode is `SIMATIC_IPC_DEVICE_BX_21A`. The shared core handles GPIO acquisition, meter polarity, caching, and hwmon registration.

## Risks
The table depends on ACPI GPIO controller IDs and line numbers. BX-21A meter initial polarity is special-cased in the core, so incorrect devmode platform data would drive the meter line incorrectly.

## Test/Build Signals
Build requires `SIEMENS_SIMATIC_IPC_BATT_ELKHARTLAKE`. Runtime validation includes binding to the generated platform device, resolving three GPIO descriptors, and exposing hwmon battery voltage state.
