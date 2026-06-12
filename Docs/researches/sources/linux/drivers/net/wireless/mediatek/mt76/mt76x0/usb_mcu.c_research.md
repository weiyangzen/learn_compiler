# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/usb_mcu.c

## Purpose
Firmware loader and MCU initializer for MT76x0 USB devices. It validates firmware headers, uploads ILM/DLM sections over USB in-band/FCE paths, starts the firmware, and records the ethtool firmware version.

## Important APIs/Data Structures
Important APIs are `mt76x0u_mcu_init`, `mt76x0u_load_firmware`, `mt76x0_get_firmware`, and `mt76x0u_upload_firmware`. Data structures include `struct mt76x02_fw_header`, firmware ILM/DLM payload layout, IVB block handling, and USB vendor request constants.

## Control Flow
Initialization enables USB DMA, skips upload if firmware is already running, requests `MT7610E_FIRMWARE` with fallback to `MT7610U_FIRMWARE`, validates length fields, configures FCE/DMA registers, resets the MCU firmware path, uploads ILM then DLM chunks, sends IVB through a vendor request, waits for `MT_MCU_COM_REG0`, and marks the MCU running.

## Dependencies
Depends on Linux firmware loading, mt76 USB vendor/bulk helpers, shared mt76x02 USB MCU chunk sender, mt76x0 firmware-running detection, and shared MCU header formats.

## Integration Points
Called from `mt76x0u_init_hardware` before generic mt76x0 hardware setup. Its firmware version update feeds ethtool reporting through the shared mt76x02 MCU helper.

## Risks
Invalid size/header handling returns `-ENOENT`; upload failures or firmware-start polling return transport/time-out errors. The fallback firmware selection can mask packaging mistakes, and the raw FCE register sequence is hardware-specific.

## Test/Build Signals
Compile requires firmware symbols and mt76x02 USB MCU exports. Runtime signals include debug firmware version/build logs, fallback info log, `Invalid firmware image`, upload failure messages, and `Firmware failed to start`.
