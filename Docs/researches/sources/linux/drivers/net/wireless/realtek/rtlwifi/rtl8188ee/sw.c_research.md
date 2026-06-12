# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/sw.c

## Purpose

`sw.c` is the RTL8188EE PCI driver registration and software-state setup file. It initializes driver-private defaults, requests firmware, wires the chip-specific `rtl_hal_ops`, maps generic rtlwifi register IDs to RTL8188EE registers, exposes module parameters, and registers the PCI driver.

## Important APIs/Data Structures

Key routines are `rtl88e_init_sw_vars()`, `rtl88e_deinit_sw_vars()`, `rtl88e_init_aspm_vars()`, and `rtl88e_get_btc_status()`. Core data structures are `rtl8188ee_hal_ops`, `rtl88ee_mod_params`, `rtl88ee_hal_cfg`, `rtl88ee_pci_ids`, and `rtl88ee_driver`. The HAL ops table references init, interrupt, hw, PHY, DM, LED, security, descriptor, and register callbacks. The HAL cfg maps generic rtlwifi constants to `reg.h` addresses and bit masks.

## Control Flow

On PCI probe, generic `rtl_pci_probe` receives `rtl88ee_hal_cfg` from the device ID entry and calls the HAL callbacks. Software init configures BT defaults, DM flags, TX/RX config masks, interrupts, power-save module parameters, ASPM constants, firmware buffer allocation, asynchronous firmware request for `rtlwifi/rtl8188efw.bin`, early-mode queues, and timers. Deinit frees firmware storage and deletes timers. Module load registers the `pci_driver`; module unload disconnects it through the generic PCI removal path.

## Dependencies

This file includes rtlwifi core, PCI, chip register/definition, PHY, DM, hardware, TRX, LED, and table headers. It depends on kernel firmware loading, timers, module parameters, `vzalloc`/`vfree`, and PCI module macros. Most functions referenced in the HAL ops table are implemented in other RTL8188EE files outside this work item.

## Integration Points

This is the binding point between Linux PCI IDs and rtlwifi's generic framework. It exposes `rtl88e_phy_set_bw_mode`, `rtl88e_phy_sw_chnl`, descriptor functions from `trx.c`, RF/BB register accessors from PHY code, and firmware callback `rtl_fw_cb`. Module parameters such as `swenc`, `ips`, `fwlps`, `msi`, and `aspm` feed runtime policy.

## Risks

Firmware request is asynchronous, so code must tolerate firmware not being ready until the callback completes. Init partially allocates resources before firmware request failure paths; deinit must match that state. The HAL ops table is large, so a wrong callback or register map entry can create failures far from probe. Default power-save and ASPM settings affect stability on sensitive PCIe platforms.

## Test/Build Signals

Build signals include successful module compilation and resolved HAL callback symbols. Runtime signals are module load, PCI probe for vendor Realtek device `0x8179`, firmware load of `rtl8188efw.bin`, interrupt enablement, queue setup, scan/association, traffic, module parameters taking effect, and clean remove/suspend/resume without timer or firmware-buffer warnings.
