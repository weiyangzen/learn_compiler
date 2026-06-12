# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc-batt-apollolake.c

## Purpose
This Siemens SIMATIC IPC battery frontend supplies Apollo Lake GPIO mappings for IPC127E-style CMOS battery monitoring and delegates the common hwmon logic to `simatic-ipc-batt.c`.

## Important APIs/Data Structures
`simatic_ipc_batt_gpio_table_127e` maps three GPIOs from `apollolake-pinctrl.0` and `apollolake-pinctrl.1` to empty, low, and meter channels. The platform driver is named by `KBUILD_MODNAME` and has a platform alias matching the module name.

## Control Flow
Probe calls `simatic_ipc_batt_probe(pdev, &simatic_ipc_batt_gpio_table_127e)`. Remove calls `simatic_ipc_batt_remove()` with the same table.

## Dependencies
The module depends on GPIO lookup-table APIs, platform devices, and the exported core SIMATIC battery functions. It declares a soft dependency on `simatic-ipc-batt` and `apollolake-pinctrl`.

## Integration Points
`simatic-ipc.c` creates a platform device named for the Apollo Lake battery module when station mode is `SIMATIC_IPC_DEVICE_127E`. The core driver sets the table `dev_id` to the platform device name before adding it.

## Risks
GPIO controller names and line numbers are hard-coded. Any firmware or pinctrl naming change can break battery detection. The meter GPIO polarity is handled by the shared core according to devmode.

## Test/Build Signals
Build requires `SIEMENS_SIMATIC_IPC_BATT_APOLLOLAKE`. Runtime signals include platform-driver binding, successful GPIO descriptor acquisition for all three lines, and hwmon readings through the shared battery core.
