# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/mcu.h

## Purpose
This header declares MT76x0 MCU constants, calibration command IDs, bus-specific MCU initialization entry points, and a firmware-running status helper.

## Important APIs/data structures
Constants include `MT_MCU_IVB_SIZE`, `MT_MCU_DLM_OFFSET`, and `MT_MCU_MEMMAP_RF`. `enum mcu_calibrate` defines calibration command IDs used by PHY code, including R, RXDCOC, LC, LOFT, TXIQ, BW, DPD, RXIQ, TXDCOC, group delay, VCO, no-signal, and full calibration. Declared entry points are `mt76x0e_mcu_init()` and `mt76x0u_mcu_init()`. `mt76x0_firmware_running()` reads `MT_MCU_COM_REG0` and expects value `1`.

## Control flow
Only the inline firmware status helper executes code. It performs a register read and compares the MCU communication register against the firmware-ready marker. Calibration enum values are consumed by calls such as `mt76x02_mcu_calibrate()`.

## Dependencies
The header includes `../mt76x02_mcu.h` for shared MCU definitions and register constants. It forward-declares `struct mt76x02_dev` and relies on mt76 register access through `mt76_rr()`.

## Integration points
`pci_mcu.c` implements `mt76x0e_mcu_init()` and uses the IVB/DLM constants for firmware placement. `phy.c` uses `enum mcu_calibrate` values during channel and periodic calibration. `init.c` includes this header for MCU function setup during hardware initialization.

## Risks
Calibration IDs must match firmware expectations. Changing enum values can silently run the wrong calibration. The firmware-running helper assumes a single ready value in `MT_MCU_COM_REG0`; if firmware protocol changes, probe may mis-detect readiness.

## Test/build signals
Build signals include successful references from PCIe and USB MCU code. Runtime signals are successful firmware boot, `MT_MCU_COM_REG0` reaching `1`, and calibration commands completing without firmware timeouts.
