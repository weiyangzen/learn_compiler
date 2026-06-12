# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/reg.h

## Purpose
This header is the RTL8192D register map and bitfield catalog. It assigns symbolic names to MAC, system, firmware, interrupt, TX/RX DMA, beacon, EDCA, security, EFUSE, PHY, and RF-related registers and masks used by the common and PCI-specific driver code.

## Important APIs/Data Structures
The file primarily contains `#define` constants for register offsets such as firmware download/status, H2C mailboxes, RCR/TCR, interrupt masks, beacon controls, LLT, EDCA, CAM/security, GPIO/LED, PHY/BB, RF, and EFUSE offsets. It also defines bit masks and helper constants consumed by register read/write code.

## Control Flow
No runtime control flow exists. The header provides compile-time symbolic addresses and masks used throughout the driver.

## Dependencies
It relies on Linux bit macros and shared rtlwifi definitions for some masks. It is included by nearly every file in the listed subset because direct hardware register programming dominates this driver.

## Integration Points
`dm_common.c`, `fw_common.c`, `hw_common.c`, `phy_common.c`, `rf_common.c`, `rtl8192de/hw.c`, `rtl8192de/fw.c`, and `rtl8192de/led.c` use these constants for all device IO. Build correctness of the whole subset depends on this header matching the hardware programming model.

## Risks
Register constants are high-risk maintenance points: a wrong offset or mask can corrupt unrelated device state, break firmware loading, disable interrupts, misprogram RF power, or affect security CAM. Since many values are magic hardware numbers, review requires datasheet or known-good driver comparison.

## Test/Build Signals
Compile errors reveal missing or renamed constants. Runtime signals include successful device init, firmware boot, interrupts, RX/TX, LED behavior, security, and RF calibration. Hardware bring-up failures often trace back to wrong constants in this file.
