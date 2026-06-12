# Research: sources/linux/drivers/usb/renesas_usbhs/rza2.c

## Purpose
`rza2.c` provides Renesas USBHS platform glue for RZ/A2 and RZ/G2L-style SoCs. It supplies hardware-init, hardware-exit, power-control, and platform-parameter tables consumed by the shared `renesas_usbhs` core.

## Important APIs/Data Structures
The file exports two `const struct renesas_usbhs_platform_info` instances: `usbhs_rza2_plat_info` and `usbhs_rzg2l_plat_info`. Both fill `platform_callback` with `usbhs_rza2_hardware_init`, `usbhs_rza2_hardware_exit`, `usbhs_rza2_power_ctrl`, and `usbhs_get_id_as_gadget`; their `driver_param` entries advertise controller capabilities such as `has_cnen`, `cfifo_byte_addr`, and, for RZ/A2 only, `has_new_pipe_configs`.

## Control Flow
Probe-side core code calls `hardware_init`, which obtains the named PHY `"usb"` with `phy_get()` and stores it in `priv->phy`. Runtime power transitions call `power_ctrl`: enable initializes the PHY, sets the `SUSPM` bit in `SUSPMODE`, waits 100 microseconds for PLL stability, then powers the PHY on; disable clears `SUSPM`, powers the PHY off, and exits the PHY. Remove calls `hardware_exit`, returning the PHY reference and clearing `priv->phy`.

## Dependencies
This file depends on Linux PHY APIs, platform-device ownership from the USBHS core, `usbhs_pdev_to_priv()`, `usbhs_bset()`, and register symbols from the local `common.h`/`rza.h` headers. It assumes the device tree or platform description provides a PHY named `"usb"`.

## Integration Points
The platform-info symbols are selected by the Renesas USBHS platform driver for matching SoCs. The common core owns the memory-mapped register base and calls back here for SoC-specific PHY and suspend-mode sequencing, while gadget identity is delegated to `usbhs_get_id_as_gadget`.

## Risks
Missing or misnamed PHY resources fail hardware init. `usbhs_rza2_power_ctrl()` sets `SUSPM` even if `phy_init()` failed, then skips `phy_power_on()` only after the register write, so error paths depend on the core recovering cleanly. The 100 microsecond delay is a fixed hardware timing assumption.

## Test/Build Signals
Build coverage comes from compiling the Renesas USBHS driver for RZ/A2 or RZ/G2L configs. Useful runtime signals are successful PHY acquisition, absence of `-ENODEV` from power control, stable gadget enumeration, and correct suspend/resume behavior around the `SUSPMODE` register sequence.
