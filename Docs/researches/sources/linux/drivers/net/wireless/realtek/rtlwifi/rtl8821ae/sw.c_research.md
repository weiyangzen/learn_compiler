# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/sw.c

## Purpose
`sw.c` is the PCI module glue for the RTL8821AE/RTL8812AE driver. It initializes software defaults, requests firmware, defines HAL operation callbacks, maps generic rtlwifi register IDs to chip registers, declares PCI IDs/module parameters, and registers the PCI driver.

## Important APIs/data structures
- Initialization helpers:
  - `rtl8821ae_init_aspm_vars()`
  - `rtl8821ae_init_sw_vars()`
  - `rtl8821ae_deinit_sw_vars()`
  - `rtl8821ae_get_btc_status()`
- HAL registration objects:
  - `rtl8821ae_hal_ops`
  - `rtl8821ae_mod_params`
  - `rtl8821ae_hal_cfg`
  - `rtl8821ae_pci_ids`
  - `rtl8821ae_driver`
- Key state configured:
  - PCI ASPM constants and interrupt masks.
  - MAC HT/VHT capability defaults.
  - power-save control defaults.
  - firmware buffers and firmware file names.
  - rtlwifi register/security/rate maps.

## Control flow
- `rtl8821ae_init_sw_vars()` initializes Bluetooth coexistence hooks, DM state, transmit/receive config masks, interrupt masks, WoWLAN flags, LPS/IPS module-parameter state, ASPM constants, and firmware buffers.
- Firmware selection branches on `rtlhal->hw_type`: RTL8812AE uses `rtl8812aefw*.bin`; RTL8821AE uses `rtl8821aefw_29.bin` and WoWLAN firmware.
- Normal and WoWLAN firmware are requested asynchronously through `request_firmware_nowait()` using `rtl_fw_cb` and `rtl_wowlan_fw_cb`. Allocation/request failures free firmware buffers and return failure.
- `rtl8821ae_deinit_sw_vars()` frees the normal firmware buffer and conditionally frees the WoWLAN buffer when `USE_SPECIFIC_FW_TO_SUPPORT_WOWLAN` is enabled.
- The module-level path registers `rtl8821ae_driver` through `module_pci_driver()`, so PCI probe/remove are delegated to common rtlwifi PCI functions using `rtl8821ae_hal_cfg`.

## Dependencies
- Common rtlwifi PCI/core infrastructure: `rtl_pci_probe`, `rtl_pci_disconnect`, power-management callbacks, HAL operation structure.
- Chip-specific modules for PHY, DM, HW, firmware, TRX, LED, tables, and Bluetooth coexistence.
- Linux firmware loader, module-parameter support, PCI ID table support, and vmalloc/vfree.

## Integration points
- `rtl8821ae_hal_ops` is the main dispatch table used by common rtlwifi code for EEPROM reading, interrupt handling, hardware init/disable, descriptors, RF/BB access, channel changes, security, rate control, WoWLAN patterns, and C2H reports.
- `rtl8821ae_hal_cfg` connects generic rtlwifi register map slots to RTL8821AE register constants and advertises VHT support.
- PCI device IDs bind Realtek vendor devices `0x8812` and `0x8821` to this HAL config.
- Module parameters expose software crypto, IPS/LPS, MSI, ASPM, interrupt-clear, watchdog, and debug tuning to users.

## Risks
- Firmware requests are asynchronous; cleanup must coordinate with callbacks elsewhere. Failure paths free buffers but rely on callback completion handling outside this file.
- `rtl8821ae_deinit_sw_vars()` only frees `wowlan_firmware` under a compile-time conditional, while allocation is unconditional here.
- Register-map mistakes affect common rtlwifi features such as CAM/security, EFUSE access, interrupt handling, and rate mapping.
- Defaults such as MSI enabled, ASPM enabled, and firmware-controlled LPS can expose platform-specific PCIe or power-save regressions.
- Hardware type drives firmware choice, so incorrect chip-version detection causes wrong firmware names.

## Test/build signals
- Build signals include successful module compilation and resolution of all `rtl8821ae_hal_ops` callbacks.
- Runtime probe should log the selected firmware names and complete both async firmware requests.
- `MODULE_FIRMWARE()` declarations list all required firmware blobs for packaging checks.
- PCI binding can be validated by devices with IDs `10ec:8812` and `10ec:8821` attaching to `rtl8821ae_pci`.
