# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/pci_mcu.c

## Purpose
PCIe firmware and MCU initialization for MT76x2E. It loads the ROM patch, loads ILM/DLM firmware through PCI remap windows, installs MCU ops, and provides firmware restart support.

## Important APIs/Data Structures
Important APIs are `mt76x2_mcu_init` and internal `mt76pci_load_rom_patch`, `mt76pci_load_firmware`, and `mt76pci_mcu_restart`. Data structures are shared firmware and patch headers plus remap/memory constants from `mcu.h`.

## Control Flow
MCU init installs common mt76x02 MCU ops, loads the ROM patch under a hardware semaphore when needed, loads firmware by copying ILM/DLM sections to remapped device memory, triggers firmware via interrupt level, waits for `MT_MCU_COM_REG0`, records version, then selects queue mode. Restart cleans MCU, resets MAC, reloads firmware, and resets WPDMA indices.

## Dependencies
Depends on Linux firmware loader, shared mt76x02 MCU helpers, mt76x2 EEPROM config, PCI remap registers, and mt76 register copy operations.

## Integration Points
Called from PCI hardware init and watchdog reset via `mcu_restart`. It supplies firmware runtime needed by PHY calibration, channel switching, and radio control.

## Risks
ROM patch semaphore handling and revision-specific patch flags are hardware-sensitive. Firmware length validation must match headers. Restart resets MAC state and must coordinate with watchdog reset logic.

## Test/Build Signals
Build requires firmware names and MCU headers. Runtime signals include ROM patch build log, firmware version/build logs, `Firmware running!`, queue select success, and watchdog restart recovery.
