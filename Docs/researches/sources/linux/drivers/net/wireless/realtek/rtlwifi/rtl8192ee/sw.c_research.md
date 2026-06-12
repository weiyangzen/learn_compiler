# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/sw.c

## Purpose
This file registers the RTL8192EE PCI driver with the rtlwifi core. It supplies software initialization and teardown, module parameters, the `rtl_hal_ops` callback table, the `rtl_hal_cfg` register/constant map, PCI IDs, firmware metadata, and module boilerplate for the Realtek 8192EE 802.11n PCI device.

## Important APIs and Data Structures
- `rtl92ee_init_sw_vars()` initializes bluetooth coexistence hooks, dynamic-management defaults, TX/RX configuration masks, interrupt masks, power-save knobs, ASPM constants, firmware buffer allocation, and asynchronous firmware request for `rtlwifi/rtl8192eefw.bin`.
- `rtl92ee_deinit_sw_vars()` releases `rtlhal.pfirmware`.
- `rtl8192ee_hal_ops` binds this chip to the rtlwifi operational surface: hardware init, interrupt control, beacon/QoS setup, RX/TX descriptor handling, PHY/RF access, firmware H2C commands, LED control, security, and bluetooth coexistence.
- `rtl92ee_hal_cfg` maps abstract rtlwifi register and security identifiers to 8192EE-specific constants and descriptor rate constants.
- `rtl92ee_mod_params` exposes runtime module options for crypto, power save, MSI, DMA width, ASPM, and debug behavior.

## Control Flow
PCI probe reaches the generic `rtl_pci_probe` through `module_pci_driver()`, which consumes `rtl92ee_hal_cfg`. The core calls `init_sw_vars`, which sets device policy, allocates a 0x8000 firmware staging buffer, and starts `request_firmware_nowait()` with `rtl_fw_cb`. On unload or initialization failure, the local teardown frees the staged firmware buffer. Runtime operations later enter this file indirectly through the function pointers published in `rtl8192ee_hal_ops`.

## Dependencies
The file depends on the local 8192EE headers for register definitions, PHY/DM/HW/FW/TRX/LED/table functions, rtlwifi shared `wifi.h`, `core.h`, `pci.h`, and bluetooth coexistence ops from `../btcoexist/rtl_btc.h`. Linux dependencies include firmware loading, module registration, and `vzalloc`/`vfree`.

## Integration Points
The major integration point is the `rtl_hal_ops` table: `trx.c` supplies descriptor callbacks, `hw.c` supplies hardware lifecycle and security callbacks, `phy.c` supplies channel/bandwidth/RF access, `fw.c` supplies H2C commands, `dm.c` supplies watchdog work, and `led.c` supplies LED control. The register map in `rtl92ee_hal_cfg` lets common rtlwifi code address chip-specific registers without knowing raw offsets.

## Risks
Firmware allocation and asynchronous loading are hard dependencies; failure returns `1`, not a negative errno, so callers must treat any nonzero as failure. ASPM defaults are set aggressively and can affect PCIe stability. The operations table is broad, so an incorrect callback or map entry can break unrelated paths such as security, beaconing, RX, or power management. `rtl92ee_get_btc_status()` always returns true, so coexistence paths may assume bluetooth coexistence support even if hardware state differs.

## Test and Build Signals
Build signals include successful compilation of module parameters, `MODULE_FIRMWARE`, PCI device table, and every referenced callback in `rtl8192ee_hal_ops`. Runtime signals include the log line selecting `rtlwifi/rtl8192eefw.bin`, successful firmware callback, interrupt mask programming through the mapped registers, and correct invocation of descriptor, PHY, LED, and watchdog callbacks through rtlwifi core operations.
