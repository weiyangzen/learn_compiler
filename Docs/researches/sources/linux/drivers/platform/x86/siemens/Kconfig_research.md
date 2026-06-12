# Research: sources/linux/drivers/platform/x86/siemens/Kconfig

## Purpose
This Kconfig file defines build options for Siemens SIMATIC IPC platform support and its CMOS battery monitoring variants. It separates the class/identification driver from the shared battery driver and SoC/GPIO-provider-specific battery frontends.

## Important APIs/Data Structures
The relevant symbols are `SIEMENS_SIMATIC_IPC`, `SIEMENS_SIMATIC_IPC_BATT`, `SIEMENS_SIMATIC_IPC_BATT_APOLLOLAKE`, `SIEMENS_SIMATIC_IPC_BATT_ELKHARTLAKE`, and `SIEMENS_SIMATIC_IPC_BATT_F7188X`. Defaults chain battery support to the core SIMATIC option.

## Control Flow
Kconfig dependency flow is declarative: the class driver is standalone; the core battery driver depends on `HWMON` and the class driver; Apollo Lake, Elkhart Lake, and F7188x variants depend on their pinctrl/GPIO providers plus the core battery driver.

## Dependencies
The file names dependencies on `HWMON`, `PINCTRL_BROXTON`, `PINCTRL_ELKHARTLAKE`, `GPIO_F7188X`, `PINCTRL_ALDERLAKE`, and `SIEMENS_SIMATIC_IPC_BATT`.

## Integration Points
These symbols control which objects the adjacent Makefile builds. They also align with platform-device names created by `simatic-ipc.c`, where station-specific battery devices select one of the battery frontend modules.

## Risks
Incorrect dependency choices can build a frontend without the GPIO provider required by its lookup table. The `default` relationships pull battery support in with the class driver, which is convenient but can surprise minimal configurations.

## Test/Build Signals
Configuration tests should verify that enabling `SIEMENS_SIMATIC_IPC` exposes the battery symbols and that each selected frontend pulls or requires the appropriate GPIO/pinctrl dependency before object compilation.
