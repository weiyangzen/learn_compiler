# Research: sources/linux/drivers/gpio/gpio-imx-scu.c

## Purpose
This driver exposes NXP i.MX SCU-controlled board resources as a small output-only gpiochip. Instead of touching MMIO registers directly, it uses the i.MX SC firmware IPC API to get and set resource controls.

## Important APIs/Data Structures
`struct scu_gpio_priv` stores the gpiochip, mutex, device pointer, and SCU IPC handle. `scu_rsrc_arr` maps GPIO offsets to `IMX_SC_R_BOARD_R0` through `IMX_SC_R_BOARD_R7`. Core callbacks are `imx_scu_gpio_get`, `imx_scu_gpio_set`, and `imx_scu_gpio_get_direction`.

## Control Flow
Probe allocates private data, obtains the SCU IPC handle with `imx_scu_get_handle`, initializes a mutex, fills an eight-line dynamic gpiochip, and registers it. Get and set operations serialize firmware IPC calls under the mutex and return firmware error codes on failure.

## Dependencies
It depends on `linux/firmware/imx/svc/rm.h`, i.MX resource IDs from dt-bindings, platform probing, and gpiolib. It registers through `subsys_initcall_sync`, making it available early.

## Integration Points
The OF compatible is `fsl,imx8qxp-sc-gpio`. It integrates with firmware-managed pins rather than the pinctrl/MMIO register model; gpiolib consumers see normal GPIO values while actual control goes through SCU.

## Risks
All lines report output direction only; no direction input/output callbacks are provided. Offset validity relies on gpiolib bounds checking against `ngpio`. Firmware latency and failure modes directly affect GPIO operations and require `can_sleep`-style consumer expectations even though `can_sleep` is not explicitly set.

## Test/Build Signals
Build signals include firmware API availability and platform driver registration. Runtime tests should verify SCU handle acquisition, all eight resource mappings, get/set error propagation, and successful registration on `fsl,imx8qxp-sc-gpio` firmware descriptions.
