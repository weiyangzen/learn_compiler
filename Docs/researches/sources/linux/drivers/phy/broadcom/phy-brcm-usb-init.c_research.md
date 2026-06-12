# Research: sources/linux/drivers/phy/broadcom/phy-brcm-usb-init.c

## Purpose
This file contains Broadcom STB USB PHY controller bring-up and shutdown logic shared by the platform driver. It selects chip-family-specific register bit mappings, programs USB2 and USB3 PHY workarounds, controls host/device/DRD port mode, and exposes init operation tables consumed by `phy-brcm-usb.c`.

## Important APIs/data structures
The main externally visible APIs are `brcm_usb_dvr_init_4908()` and `brcm_usb_dvr_init_7445()`, which fill `struct brcm_usb_init_params` with `selected_family`, `family_name`, `usb_reg_bits_map`, and `ops`. The file's central data structures are `enum brcm_family_type`, `id_to_type_table[]`, `family_names[]`, and `usb_reg_bits_map_table[][]`, which convert SoC family/product IDs into register masks for optional or moved USB control bits. `bcm7445_ops` is the `struct brcm_usb_init_ops` implementation used by the driver, with hooks for IPP/IOC setup, common init, EHCI/OHCI init, XHCI init, uninit, and DRD selection. Helper macros such as `USB_CTRL_SET_FAMILY()` and `USB_CTRL_MASK_FAMILY()` keep register accesses conditional on the selected family's supported bit layout.

## Control flow
The driver calls one of the `brcm_usb_dvr_init_*()` functions during probe, which chooses the family mapping and operation table. During runtime, `usb_init_ipp()` programs polarity and strap overrides, `usb_init_common()` clears wake status, powers up PLL/control blocks, applies USB2 LDO and eye fixes, enables SCB interfaces, handles family errata, and programs device/DRD mode bits. USB2 host paths call `usb_init_eohci()` to release USB20 reset, program endian bits, and apply selected bridge or keep-alive workarounds. USB3 paths call `usb_init_xhci()` to clear IDDQ, restart the PHY PLL sequence, apply MDIO-based USB3 workarounds, deassert XHCI reset, and apply an OTP workaround for 74371. Uninit paths reassert power-down, optionally enable wake, and put XHCI/USB3 PHY back into reset/IDDQ.

## Dependencies
The code depends on Linux I/O helpers, delays, Broadcom SoC ID helpers from `<linux/soc/brcmstb/brcmstb.h>`, and the local `phy-brcm-usb-init.h` register-access API. It assumes `params->regs[BRCM_REGS_CTRL]` is mapped and optionally uses `params->regs[BRCM_REGS_XHCI_EC]`. It relies on family IDs and product IDs supplied by the caller and on the local register definitions matching the Broadcom USB CTRL/XHCI EC hardware blocks.

## Integration points
`phy-brcm-usb.c` initializes `struct brcm_usb_init_params`, maps registers, reads device-tree properties such as `brcm,ipp`, `brcm,ioc`, and `dr_mode`, then dispatches through the `ops` table populated here. The inline wrappers in `phy-brcm-usb-init.h` call these hooks from PHY `.init`, `.exit`, suspend, resume, and sysfs DRD mode paths. The file also integrates indirectly with XHCI/EHCI/OHCI consumers by preparing the controller-side PHY and reset state before those controllers use the shared PHY provider.

## Risks
Most register operations are SoC-family-sensitive; a wrong family match or missing map entry can silently write a zero mask or program the wrong reset/power bit. MDIO sequences and hard-coded errata values are timing-sensitive and rely on fixed `udelay()`/`usleep_range()` windows. `usb_get_dual_select()` returns raw masked register bits, so it depends on the port-mode field being encoded from bit zero for supported families. The file also has many optional bit paths, making incomplete validation on a new SoC likely to fail only on specific power, suspend, USB3, or DRD scenarios.

## Test/build signals
Build coverage comes through the Broadcom USB PHY driver object that includes this file's exported init functions. Useful runtime signals include `dev_dbg()` from the caller showing the selected family name, successful USB2 and USB3 controller enumeration after PHY init, DRD sysfs `dual_select` behavior, suspend/resume with and without wake IRQ enabled, and absence of XHCI PLL lock, overcurrent, endian, or reset failures on the target SoC.
