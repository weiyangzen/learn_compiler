# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/sw.c

## Purpose
This file is the RTL8192CE PCI module entry and rtlwifi integration layer. It initializes software state, selects firmware, defines the HAL operations table, maps abstract rtlwifi register ids to RTL8192CE registers, exposes module parameters, declares supported PCI ids, and registers the PCI driver.

## Important APIs/Data Structures
Key internal functions are `rtl92c_init_aspm_vars`, `rtl92c_init_sw_vars`, and `rtl92c_deinit_sw_vars`. Important static data includes `rtl8192ce_hal_ops`, `rtl92ce_mod_params`, `rtl92ce_hal_cfg`, `rtl92ce_pci_ids`, `rtlwifi_pm_ops`, and `rtl92ce_driver`.

The HAL ops table binds driver functions from `hw.c`, `phy.c`, `rf.c`, `dm.c`, `led.c`, `trx.c`, and common RTL8192C code into the rtlwifi core. Module parameters include software crypto, IPS, software/firmware LPS, ASPM support, debug level, and debug mask.

## Control Flow
During probe through `rtl_pci_probe`, rtlwifi receives `rtl92ce_hal_cfg`. Software init sets Bluetooth coexistence defaults, DM defaults, TX/RX configuration masks, interrupt masks, band/mode fields, power-save settings, ASPM policy, and firmware buffer allocation. It chooses firmware based on chip version and vendor cut, then starts asynchronous firmware request through `request_firmware_nowait`.

On deinit, it frees the firmware buffer. Module load registers the PCI driver with Realtek ids `0x8191`, `0x8178`, `0x8177`, and `0x8176`; module unload disconnects through the PCI core path.

## Dependencies
The file depends on rtlwifi core, PCI, base, firmware-common, PHY-common, and local device headers. It requires firmware files `rtlwifi/rtl8192cfw.bin`, `rtlwifi/rtl8192cfwU.bin`, and `rtlwifi/rtl8192cfwU_B.bin` to be available at runtime for matching chip revisions.

## Integration Points
This is the top-level integration point for the entire `rtl8192ce` directory. The ops table references hardware init/control from `hw.c`, PHY and RF functions from `phy.c`/`rf.c`/common PHY code, dynamic management from common DM and `dm.c`, LED control from `led.c`, descriptor functions from `trx.c`, and security/rate/power helpers through rtlwifi core.

## Risks
Wrong firmware selection can prevent hardware initialization. The async firmware request means later hardware init depends on callback state in shared firmware code. Ops table mismatches can produce runtime null callbacks or wrong hardware behavior. ASPM defaults are hardware-sensitive and can affect stability. Register map entries in `rtl92ce_hal_cfg.maps` must stay aligned with `reg.h` and rtlwifi core expectations.

## Test/Build Signals
Build signals include successful module compilation and PCI modalias generation. Runtime signals include module parameter parsing, firmware request success, probe of supported PCI ids, proper HAL ops dispatch, working suspend/resume callbacks through `SIMPLE_DEV_PM_OPS`, and clean module unload with firmware buffer freed.
