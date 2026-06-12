# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mcu.c

## Purpose
This file loads the MT76x2U ROM patch and main firmware over USB and performs basic MCU/radio initialization. It validates firmware headers, configures USB DMA/FCE transfer paths, sends firmware segments to target memory offsets, starts firmware execution, and selects MCU functions.

## Important APIs/data structures
- Firmware constants: `MT7662_ROM_PATCH`, `MT7662_FIRMWARE`, `MCU_ROM_PATCH_MAX_PAYLOAD`, `MCU_FW_URB_MAX_PAYLOAD`, and ILM/DLM/ROM patch offsets.
- `mt76x2u_mcu_load_rom_patch()` handles semaphore acquisition, patch-present detection, ROM patch request, FCE setup, patch data transfer, patch enable/reset WMT, and completion polling.
- `mt76x2u_mcu_load_firmware()` validates `struct mt76x02_fw_header`, sends ILM and DLM sections, starts IVB, polls firmware start, records firmware version, and restores FCE.
- `mt76x2u_mcu_fw_init()` runs ROM patch then firmware load.
- `mt76x2u_mcu_init()` selects `Q_SELECT` and turns the radio on.

## Control flow
ROM patch loading optionally takes hardware semaphore 3, chooses the patch status register/mask by ASIC revision, exits if already patched, requests the patch image, resets firmware, enables DMA/FCE, transfers payload after the patch header, sends class/vendor commands to enable the patch and reset WMT, then polls for the patch-applied bit and releases the semaphore. Firmware loading requests the main image, verifies total size from ILM/DLM lengths, logs versions, resets firmware, configures DMA/FCE, transfers ILM then DLM, adjusts DLM offset for E3+, starts IVB, polls `MT_MCU_COM_REG0`, marks firmware running, and stores ethtool firmware version.

## Dependencies
It includes `linux/firmware.h`, `mt76x2u.h`, `eeprom.h`, and `../mt76x02_usb.h`. It depends on USB vendor requests, common MT76x02 MCU firmware send/reset helpers, register polling, firmware header layouts, and revision helpers (`is_mt7612`, `mt76xx_rev`).

## Integration points
`mt76x2u_init_hardware()` calls `mt76x2u_mcu_fw_init()` before MCU initialization and MAC reset, then calls `mt76x2u_mcu_init()` to enable firmware queue selection and radio state. Module firmware declarations in `usb.c` must match the firmware names requested here.

## Risks
Firmware and ROM patch loading is highly ordering-sensitive: semaphore handling, reset timing, FCE configuration, payload sizes, and target offsets must match hardware expectations. Early returns when a protected ROM patch is already applied skip explicit semaphore release in this file, making semaphore semantics important to review against hardware behavior. Invalid firmware size checks prevent malformed images but do not validate deeper content.

## Test/build signals
Build requires firmware header definitions and USB MCU helper symbols. Runtime signals include successful firmware request, version/build logs, no `failed to load ROM patch` or `firmware failed to start` errors, ethtool firmware version population, and working radio enable after `mt76x02_mcu_set_radio_state(true)`.
