# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/sw.c

## Purpose
`sw.c` is the RTL8723AE PCI module integration file. It initializes software variables, requests firmware, defines the HAL operation table and chip configuration map, exposes module parameters, registers PCI IDs, and installs the Linux PCI driver.

## Important APIs and Data Structures
- `rtl8723e_init_sw_vars()` initializes DM, power-save, ASPM, IRQ masks, RX/TX config, firmware buffer, BT coexistence ops, and asynchronous firmware loading.
- `rtl8723e_deinit_sw_vars()` frees the firmware buffer.
- `rtl8723e_hal_ops` maps RTL8723AE implementation functions from `hw.c`, `phy.c`, `trx.c`, `led.c`, DM, firmware, and BT coexistence into rtlwifi core callbacks.
- `rtl8723e_mod_params` supplies defaults for crypto, IPS/LPS, ASPM, MSI, debug, and watchdog.
- `rtl8723e_hal_cfg` defines chip name, BAR, callbacks, module params, register maps, EFUSE maps, CAM maps, interrupt maps, and rate code maps.
- `rtl8723e_pci_ids` matches Realtek PCI device `0x8723`.

## Control Flow
On module load, `module_pci_driver()` registers `rtl8723e_driver`. Probe is handled by shared `rtl_pci_probe()` using `rtl8723e_hal_cfg` from the PCI ID entry. During rtlwifi initialization, `rtl8723e_init_sw_vars()` runs: it initializes BT register defaults, obtains BT coexistence ops, sets dynamic-management defaults, configures 2.4 GHz single-MAC/single-PHY mode, builds RCR/IRQ masks, copies module parameter power-save/MSI choices, initializes ASPM constants, allocates a firmware buffer, chooses firmware name, and calls `request_firmware_nowait()`.

The HAL ops table directs subsequent rtlwifi actions to chip-specific functions. On removal/deinit, `rtl8723e_deinit_sw_vars()` releases the firmware buffer. PM operations delegate to shared `rtl_pci_suspend()` and `rtl_pci_resume()`.

## Dependencies
- Includes rtlwifi core, PCI, firmware, PHY, DM, HW, TRX, LED, table, BT coexistence, and common RTL8723 headers.
- Uses Linux module, PCI, firmware, and vmalloc APIs.
- Requires firmware files `rtlwifi/rtl8723fw.bin` and optionally `rtlwifi/rtl8723fw_B.bin`.

## Integration Points
- This file binds the chip-specific implementation to Linux through `struct pci_driver`.
- Shared rtlwifi PCI code consumes `rtl8723e_hal_cfg` and callback table.
- Firmware callback `rtl_fw_cb` is shared and receives `hw` as context.
- Module parameters are externally visible knobs for users and distributions.

## Risks
- Firmware selection checks `rtlhal->version` before EEPROM/chip version may be fully established in some flows; default firmware path must remain valid.
- IRQ masks and RCR defaults determine RX/TX behavior before hardware init refines them.
- Callback table omissions or wrong functions can break core operations silently at runtime.
- Asynchronous firmware request means init/deinit ordering must keep `rtlhal.pfirmware` lifetime safe.

## Test and Build Signals
- Build validates every callback symbol and map constant.
- Module load should show firmware request logs and bind to PCI ID `10ec:8723`.
- Runtime smoke tests include probe/remove, firmware callback completion, suspend/resume, module parameters, MSI/ASPM options, and basic association/TX/RX.
