# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/fw.h

## Purpose
This header defines RTL8192SE firmware image limits, firmware header/private layouts, firmware download state, H2C payload structures, H2C command IDs, firmware command-map helpers, and exported firmware command functions.

## Important APIs and Data Structures
- `struct fw_priv` is the firmware private configuration block, including HCI selection, chip/customer IDs, RF config, regulatory class, offload flags, QoS, aggregation, power-save, and reserved fields.
- `struct fw_hdr` describes signature, version, DMEM size, IMEM/SRAM image sizes, firmware private size, and embedded `fw_priv`.
- `struct rt_firmware` stores parsed firmware status, version, IMEM/EMEM buffers, raw temporary buffer, and command fragmentation threshold.
- H2C payloads include `struct h2c_set_pwrmode_parm`, `struct h2c_joinbss_rpt_parm`, `struct h2c_wpa_ptk`, and `struct h2c_wpa_two_way_parm`.
- `enum fw_status`, `enum h2c_cmd`, and `enum fw_h2c_cmd` define download and command states.

## Control Flow
The header has no runtime flow, but its macros write command maps and parameters through `LBUS_MON_ADDR` and `LBUS_ADDR_MASK`. `FW_CMD_IO_SET`, `FW_CMD_PARA_SET`, and related helpers update both hardware registers and cached `rtlhal` state.

## Dependencies
It depends on register constants such as `LBUS_MON_ADDR` and `LBUS_ADDR_MASK` being visible to includers. `phy.h` uses `hal_get_firmwareversion()` to read `struct rt_firmware` from `rtlhal.pfirmware`.

## Integration Points
`fw.c` consumes all firmware layouts and H2C IDs. `dm.c` and `phy.c` use firmware command-map constants and firmware version checks to decide how to program dynamic-management features.

## Risks
Firmware structures are hardware/firmware ABI and require 8-byte alignment comments to be respected by allocation and copying code. Limits must stay consistent with firmware file format. Command IDs must match firmware expectations; wrong IDs can affect power save, join reporting, WOWLAN, or register access commands.

## Test and Build Signals
Compile-time signals include successful layout use by `fw.c` and version macro use by `dm.c`/`phy.c`. Runtime signals include correct firmware version parsing, successful staged firmware download, accepted H2C commands, and proper command-map synchronization.
