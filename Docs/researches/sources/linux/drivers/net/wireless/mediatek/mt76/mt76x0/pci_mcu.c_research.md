# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/pci_mcu.c

## Purpose
This file implements PCIe-specific MCU initialization and firmware loading for MT76x0E devices.

## Important APIs/data structures
The exported API is `mt76x0e_mcu_init()`. The main internal function is `mt76x0e_load_firmware()`. It consumes `struct mt76x02_fw_header` firmware headers, selects `MT7610E_FIRMWARE` or `MT7650E_FIRMWARE`, uses `MT_MCU_IVB_SIZE`, `MT_MCU_DLM_OFFSET`, and `MT_MCU_IVB_ADDR`, and installs mt76 MCU ops with `mt76x02_mcu_msg_send` and `mt76x02_mcu_parse_response`.

## Control flow
Firmware loading selects the firmware file based on chip ID: non-`0x7610` devices are treated as combo chips and use the MT7650E firmware. It requests firmware, validates the header and exact file length against ILM/DLM lengths, logs version/build info, optionally takes a hardware semaphore for combo chips, uploads ILM, uploads IVB for combo chips, remaps and uploads DLM, triggers firmware by writing either `MT_MCU_INT_LEVEL` or `MT_MCU_RESET_CTL`, polls `MT_MCU_COM_REG0` for readiness, records firmware version for ethtool, releases the semaphore if used, and releases the firmware blob.

`mt76x0e_mcu_init()` assigns MCU ops, calls the loader, and sets `MT76_STATE_MCU_RUNNING` when firmware is active.

## Dependencies
The file depends on Linux firmware APIs, `mt76x0.h`, `mcu.h`, shared mt76x02 firmware header definitions, MMIO register access, firmware file names from `mt76x0.h`, and mt76x02 MCU send/parse helpers.

## Integration points
`pci.c` calls `mt76x0e_mcu_init()` during PCIe hardware initialization before common hardware init. `phy.c` later relies on `MT76_STATE_MCU_RUNNING` for MCU-mediated RF writes and calibration commands.

## Risks
Firmware size validation is strict, so header interpretation must match firmware packaging. Combo-chip semaphore handling is required to avoid conflicting firmware download ownership. ILM length is reduced by IVB size for combo chips; mistakes here can corrupt firmware placement. On errors, the function releases firmware and semaphore, but the final `err` value must be initialized by every path; the successful path relies on `err` retaining zero from earlier operations.

## Test/build signals
Runtime signals include firmware version logs, no "Could not get hardware semaphore", no "Firmware failed to start", and `MT_MCU_COM_REG0` reaching ready state. Build signals include successful linking of `mt76x0e_mcu_init()` into the PCIe object and module firmware declarations matching installed firmware names.
