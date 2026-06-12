# Research: sources/linux/drivers/reset/reset-imx-scu.c

## Purpose
This file implements reset operations mediated by the NXP i.MX SCU firmware interface.

## Important APIs/data structures
`struct imx_scu_reset` stores an `imx_sc_ipc` handle and `reset_controller_dev`. `struct imx_scu_id_map` maps Linux reset IDs to SCU resource and control IDs. `imx_scu_reset_ops` exposes `.reset`.

## Control flow
Probe obtains the SCU IPC handle, initializes one-cell OF translation, and registers the reset provider. `imx_scu_xlate()` maps reset specifier IDs through the static map. Reset operations call `imx_sc_misc_set_control()` with the mapped resource/control pair.

## Dependencies
The driver depends on `IMX_SCU`, ARM SMCCC availability through Kconfig, platform bus, OF matching, and reset-controller APIs.

## Integration points
The OF compatible is `fsl,imx-scu-reset`. Consumers use reset IDs that are translated into SCU resource/control operations.

## Risks
The static ID map must match firmware resources. Only pulse/reset is implemented; assert/deassert semantics are not exposed. Firmware call failures propagate to reset consumers.

## Test/build signals
Built by `CONFIG_RESET_IMX_SCU`. Probe success requires `imx_scu_get_handle()` to succeed and firmware to accept reset controls.
