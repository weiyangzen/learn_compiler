# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.c

## Purpose
This file implements firmware download and firmware reset helpers shared by RTL8723AE and RTL8723BE. It enables firmware download mode, writes firmware pages, performs chip-specific 8051 resets, polls firmware readiness, and wraps the complete download sequence.

## Important APIs/Data Structures
- `rtl8723_enable_fw_download` toggles firmware-download enable bits in `REG_SYS_FUNC_EN` and `REG_MCUFWDL`.
- `rtl8723_write_fw` pads firmware with dummy bytes, splits it into `FW_8192C_PAGE_SIZE` pages, and writes pages through `rtl_fw_page_write`.
- `rtl8723ae_firmware_selfreset` and `rtl8723be_firmware_selfreset` perform variant-specific microcontroller reset sequences.
- `rtl8723_fw_free_to_go` polls checksum and initialization-ready bits.
- `rtl8723_download_fw` parses optional Realtek firmware headers, handles prior firmware-running state, performs download, disables download mode, and waits for readiness.

## Control Flow
Firmware download starts by validating `rtlpriv->max_fw_size` and `rtlhal->pfirmware`, reading the firmware header/version, selecting max page count by chip variant, skipping the header when recognized by the chip HAL callback, resetting any already-running firmware, enabling download, writing all pages, disabling download, and polling `REG_MCUFWDL` for checksum and firmware-ready completion. The BE path resets through `REG_RSV_CTRL` and `REG_SYS_FUNC_EN`; the AE path writes `REG_HMETFR + 3` and waits for firmware CPU enable to clear.

## Dependencies
- Includes rtlwifi core, PCI, base, EFUSE, and `fw_common.h`.
- Uses common firmware helpers `rtl_fill_dummy` and `rtl_fw_page_write`.
- Requires `rtlpriv->cfg->ops->is_fw_header` to identify firmware header format.
- Uses register and bit constants from `fw_common.h`.

## Integration Points
- RTL8723BE software initialization requests firmware; the callback and hardware init path eventually call this common downloader.
- `sw.c` exposes `is_fw_header`, firmware names, max firmware size, and storage buffer expected by this code.
- Exported functions are available to both 8723AE and 8723BE modules.

## Risks
- `rtl8723_download_fw` logs readiness failure but returns `0` unconditionally after calling `rtl8723_fw_free_to_go`, so callers cannot rely on the return value alone.
- Page-count overflow only prints an error and still writes pages, making valid `max_page` and firmware size important.
- Header parsing assumes `rtlhal->fwsize` accurately reflects the loaded firmware size.
- Firmware reset sequences are chip-specific and can leave the device unusable if registers or delays are wrong.

## Test/Build Signals
- Build signal: all exported symbols link from `rtl8723-common.o`.
- Runtime signal: firmware version/subversion logs are sane, checksum report bit appears, `WINTINI_RDY` appears before timeout, and no "Firmware is not ready to run" message is emitted.
- Regression signal: device probe succeeds but hardware init, H2C commands, or power-save firmware features fail.
