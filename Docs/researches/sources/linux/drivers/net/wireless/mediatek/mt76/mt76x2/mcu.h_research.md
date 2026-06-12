# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.h

## Purpose
MT76x2-specific MCU register/firmware memory map and calibration command header.

## Important APIs/Data Structures
Defines PCIe remap registers, ROM patch and ILM/DLM offsets, `enum mcu_calibration`, `enum mt76x2_mcu_cr_mode`, `struct mt76x2_tssi_comp`, and prototypes for TSSI compensation and gain initialization.

## Control Flow
No runtime flow. The constants guide PCI firmware/ROM patch loading and the enum values identify calibration commands sent by PHY code.

## Dependencies
Depends on shared `mt76x02_mcu.h` and mt76x2 device types.

## Integration Points
Included by PCI MCU loader, common MCU helper, and PHY code. It bridges shared MCU command infrastructure to MT76x2 firmware-specific addresses and calibration IDs.

## Risks
Incorrect memory offsets or calibration IDs prevent firmware/patch loading or trigger wrong calibration routines. Packed TSSI layout must match firmware expectations.

## Test/Build Signals
Compile coverage comes from mt76x2 MCU/PHY objects. Runtime signals are successful ROM patch load, firmware start, and calibration command completion.
