# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/sw.c

## Purpose
This file is the RTL8192SE PCI module glue. It initializes software state, requests firmware, defines the chip-specific `rtl_hal_ops` and `rtl_hal_cfg`, binds PCI IDs, exposes module parameters, and registers the PCI driver.

## Important APIs/Data Structures
- `rtl92s_init_sw_vars` and `rtl92s_deinit_sw_vars` allocate/free firmware storage and initialize DM, power-save, PCI receive config, retry, interrupt, and ASPM state.
- `rtl92se_fw_cb` handles asynchronous firmware load into `struct rt_firmware`.
- `rtl8192se_hal_ops` wires core rtlwifi operations to RTL8192SE implementations for EEPROM, hardware init, interrupts, TX/RX descriptors, RF/PHY, LEDs, security, and power state.
- `rtl92se_hal_cfg` maps rtlwifi logical registers/capabilities to RTL8192SE register constants and descriptor rate ids.
- `rtl92se_pci_ids`, `rtl92se_mod_params`, and `rtl92se_driver` bind devices and module options.

## Control Flow
Driver probe enters the generic `rtl_pci_probe`, which receives `rtl92se_hal_cfg` from the matched PCI ID. Core initialization calls `init_sw_vars`, which sets defaults, allocates firmware memory, and starts `request_firmware_nowait`; the callback copies the firmware and completes the firmware-loading completion. During operation the rtlwifi core dispatches through `rtl8192se_hal_ops`. Removal calls deinit and generic PCI disconnect paths.

## Dependencies
The file depends on rtlwifi core, base, PCI, firmware, hardware, TRX, LED, PHY, DM, and register headers, plus Linux module and firmware APIs. It also depends on `rtlwifi/rtl8192sefw.bin` being available at runtime.

## Integration Points
This is the integration root for the RTL8192SE module: it joins mac80211, rtlwifi PCI core, firmware loading, hardware operations, descriptor handling, RF/PHY programming, security CAM, and Linux module parameters. The `maps[]` entries are used by generic rtlwifi code to access chip-specific registers.

## Risks
Firmware load is asynchronous; callers must honor `firmware_loading_complete`. If firmware is missing or too large, `max_fw_size` is cleared and initialization may fail later. The receive config and interrupt mask are dense bitfields, so accidental changes alter packet acceptance or interrupt behavior. ASPM defaults are hardware-sensitive and can affect suspend/resume or radio-off power paths.

## Test/Build Signals
Build signals include successful `rtl8192se` module compilation and `MODULE_FIRMWARE` metadata. Runtime signals are probe against supported PCI IDs, firmware callback completion without errors, no interrupt storms, successful suspend/resume, and normal traffic through the ops table.
