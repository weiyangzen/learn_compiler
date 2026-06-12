# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/sw.c

## Purpose
This file registers the RTL8723BE PCI driver with rtlwifi, initializes software/PCI/firmware variables, defines HAL operation callbacks, maps chip-specific registers into generic rtlwifi slots, declares module parameters, and binds the PCI device ID.

## Important APIs/Data Structures
- `rtl8723be_init_sw_vars` initializes BT coexistence hooks, dynamic-management defaults, TX/RX/interrupt masks, power-save settings, ASPM settings, firmware buffer allocation, and asynchronous firmware request.
- `rtl8723be_deinit_sw_vars` frees the firmware buffer.
- `rtl8723be_hal_ops` connects generic rtlwifi operations to RTL8723BE implementations for EEPROM, interrupts, hardware init/disable, beaconing, descriptors, RF/BB access, firmware H2C, security, LED control, and dynamic management.
- `rtl8723be_hal_cfg` provides PCI BAR, firmware names, operation table, module params, and register-map constants.
- `rtl8723be_pci_ids` binds Realtek PCI device `0xB723`.

## Control Flow
On module load, `module_pci_driver` registers `rtl8723be_driver`. PCI probe enters rtlwifi core code, which uses `rtl8723be_hal_cfg` and `rtl8723be_hal_ops`. During software initialization, the driver configures default runtime state, allocates `rtlhal.pfirmware`, and starts `request_firmware_nowait` for `rtlwifi/rtl8723befw_36.bin` with `rtl_fw_cb`. Module removal or init failure frees the firmware buffer. Power-management callbacks use generic PCI suspend/resume helpers through `SIMPLE_DEV_PM_OPS`.

## Dependencies
- Includes rtlwifi core, PCI, RTL8723BE local modules, RTL8723 common PHY/DM/FW headers, and BT coexistence operations.
- Requires Linux firmware loading, vmalloc, module, and PCI infrastructure.
- Relies on many chip-specific functions declared in the included local headers but implemented outside this file.

## Integration Points
- This is the central integration point between Linux PCI/module infrastructure, mac80211 via rtlwifi, and chip-specific RTL8723BE implementation files.
- Firmware handling uses `rtl_fw_cb` and common firmware download code through `rtl8723com/fw_common.c`.
- Common RTL8723 routines are wired through operation callbacks for BB access, dynamic-management init, and firmware commands.
- Module parameters such as `ips`, `fwlps`, `msi`, `aspm`, and `ant_sel` shape runtime behavior.

## Risks
- Firmware allocation and async request errors must clean up correctly; otherwise hardware init later sees a null or stale firmware pointer.
- Register-map mistakes in `rtl8723be_hal_cfg.maps` can break generic rtlwifi code far from this file.
- Default power-save and ASPM settings interact with platform PCIe behavior and can cause suspend/resume or link-power regressions.
- `rtl8723be_get_btc_status` always returns true, so BT coexistence paths assume support is present.

## Test/Build Signals
- Build signal: module links only if every function referenced by `rtl8723be_hal_ops` is available.
- Runtime signal: PCI device probes, firmware request succeeds, module parameters appear, and firmware download reaches ready state.
- Integration signal: interrupts, TX/RX descriptors, hardware security, channel switching, suspend/resume, and LED callbacks operate through the HAL table.
