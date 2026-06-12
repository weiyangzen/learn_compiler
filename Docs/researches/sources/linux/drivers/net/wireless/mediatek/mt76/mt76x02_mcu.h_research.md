# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.h

## Purpose
Shared MCU register, command, firmware-header, and helper declarations for mt76x02 devices.

## Important APIs/Data Structures
Defines MCU communication registers, memory-map constants, in-band packet size, command enums (`CMD_*`), power modes, function selector values, `struct mt76x02_fw_header`, `struct mt76x02_patch_header`, and prototypes for common MCU operations.

## Control Flow
There is no executable flow. The header defines the command IDs and payload header structures used by firmware loaders, USB/PCI MCU transports, PHY calibration, radio power transitions, and ethtool version reporting.

## Dependencies
Depends on `mt76x02.h`, endian annotations, and firmware/MCU conventions used by MediaTek mt76x02 hardware.

## Integration Points
Included by USB MCU, PCI MCU, common MCU, and mt76x2 MCU headers. Firmware loaders depend on header layout to validate ILM/DLM and patch payloads.

## Risks
Command ID or structure layout changes can break firmware communication across both USB and PCI. Function selector value overlap is intentional for bus-specific uses and must be interpreted with context.

## Test/Build Signals
Compile coverage comes from all MCU transport and firmware loader files. Runtime validation is command response success, firmware startup, calibration completion, and correct firmware version reporting.
