# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.c

## Purpose
`sw.c` is the RTL8192DE PCI module glue. It initializes driver software state, declares module parameters and PCI IDs, builds the `rtl_hal_ops` dispatch table, maps generic rtlwifi register identifiers to RTL8192DE registers, registers the PCI driver, and defines global locks used by dual-MAC paths.

## Important APIs and Data Structures
Important internal functions are `rtl92d_init_aspm_vars()`, `rtl92d_init_sw_vars()`, and `rtl92d_deinit_sw_vars()`. The central data structures are `rtl8192de_hal_ops`, `rtl92de_mod_params`, `rtl92de_hal_cfg`, `rtl92de_pci_ids`, and `rtl92de_driver`. The file defines `globalmutex_power`, `globalmutex_for_fwdownload`, and `globalmutex_for_power_and_efuse` for cross-MAC coordination.

## Control Flow
Module loading calls `rtl92de_module_init()`, which registers the PCI driver. On probe, the rtlwifi PCI core receives `rtl92de_hal_cfg` and uses `rtl8192de_hal_ops`. Software initialization sets DM defaults, chooses an initial channel from the current band, adjusts dual-MAC receive buffer behavior, fills TX/RX config and IRQ masks, initializes power-save policy from module parameters, sets ASPM constants, initializes per-TID wait queues, allocates a firmware buffer, and starts asynchronous firmware loading for `rtlwifi/rtl8192defw.bin`. Deinit frees firmware memory and purges wait queues.

## Dependencies
This file includes rtlwifi core, PCI, base helpers, shared RTL8192D register/definition/DM/HW/PHY/TRX headers, and local PHY/DM/HW/SW/TRX/LED headers. It depends on many functions implemented outside the listed subset through the ops table, such as EEPROM reading, hardware init/disable, interrupt handling, RX descriptor query, security, and shared rate/DM helpers.

## Integration Points
The ops table connects `phy.c` functions, `trx.c` descriptor functions, local LED control, local hardware functions, and shared RTL8192D routines to the rtlwifi core. PCI IDs `0x8193` and `0x002B` bind this module to supported devices. Module parameters expose crypto, debug, inactive power save, software/firmware LPS, and ASPM policy.

## Risks
Because `rtl92de_hal_cfg` is the main integration object, wrong function pointers or register maps can cause broad runtime failures. Firmware allocation and asynchronous request failure paths must leave `pfirmware` consistent. The global locks are shared by low-level dual-MAC code, so removing or duplicating them would break power/firmware/EFUSE coordination. Module parameters are read-only or debug-tunable and should not be changed without considering user-visible behavior.

## Test and Build Signals
Build signals include successful module compilation and symbol resolution for every ops-table function and mapped register constant. Runtime signals include successful PCI probe, firmware request log lines, no firmware allocation failures, correct module parameter exposure, and successful unload through `pci_unregister_driver()`.
