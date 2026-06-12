# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.c

## Purpose
`fw.c` implements RTL8192DU firmware download and firmware initialization handoff. It parses the firmware header, skips it when present, resets already-running firmware if necessary, writes firmware into the device, waits for readiness, and initializes firmware-side state.

## Important APIs and Data Structures
The exported API is `rtl92du_download_fw()`. It uses `struct rtl_priv`, `struct rtl_hal`, firmware header macros such as `GET_FIRMWARE_HDR_VERSION()`, `GET_FIRMWARE_HDR_SUB_VER()`, `GET_FIRMWARE_HDR_SIGNATURE()`, and `IS_FW_HEADER_EXIST()`, and shared firmware helpers `rtl92d_is_fw_downloaded()`, `rtl92d_firmware_selfreset()`, `rtl92d_enable_fw_download()`, `rtl92d_write_fw()`, `rtl92d_fw_free_to_go()`, and `rtl92d_fw_init()`.

## Control Flow
The function first rejects missing firmware storage. It records firmware version and subversion from the loaded image, skips a 32-byte header when detected, and bypasses the write path if firmware is already downloaded. If the MCU is already running RAM code, it requests a firmware self-reset and clears `REG_MCUFWDL`. It then enables firmware download, writes the firmware payload, disables download mode, waits for firmware to be free-to-go, logs failure if not ready, and always proceeds to firmware initialization before returning.

## Dependencies
This file includes rtlwifi core, shared RTL8192D register/definition/firmware-common headers, and local `fw.h`. It depends on `rtlhal->pfirmware`, `rtlhal->fwsize`, and `rtlpriv->max_fw_size` having been populated by software initialization before hardware init calls it.

## Integration Points
`hw.c` calls `rtl92du_download_fw()` during `rtl92du_hw_init()` after MAC power and LLT setup. The firmware buffer is requested by the driver's software initialization path outside this file. Firmware readiness gates later H2C commands and DM RSSI reporting.

## Risks
Header parsing assumes the image is large enough for a 32-byte skip when a header exists. A zero `max_fw_size` or missing firmware pointer returns a generic failure. If firmware readiness fails, the function still calls firmware init and returns that result, so callers must interpret errors carefully. Resetting an already-running MCU is register-order sensitive.

## Test and Build Signals
Build success confirms firmware helper macros and functions resolve. Runtime signals include logged firmware version/subversion, no `fw is not ready to run!` error, successful hardware init continuation, and functioning H2C firmware commands.
