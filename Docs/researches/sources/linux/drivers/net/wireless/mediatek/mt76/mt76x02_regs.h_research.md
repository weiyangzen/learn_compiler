# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_regs.h

## Purpose
Hardware register map and bitfield definitions for mt76x02 devices. It is the central ABI between driver code and MAC, DMA, BBP, RF, EEPROM, MCU, WCID, key, and beacon registers.

## Important APIs/Data Structures
Defines address constants, masks, helper macros such as `MT_BBP`, queue/interrupt bits, WPDMA fields, MAC control/status registers, protection/EDCA/txpower fields, WCID/key memory layout, and small hardware layout structs `mt76_wcid_addr` and `mt76_wcid_key` plus cipher enum.

## Control Flow
No executable control flow. Implementation files use these definitions to compose register reads/writes, poll status bits, configure descriptor engines, set keys/WCIDs, program beacons, and parse status FIFOs.

## Dependencies
Depends on kernel bit macros and the hardware datasheet semantics embodied by the constants. It is included through `mt76x02.h` by nearly every file in this subset.

## Integration Points
All shared and chip-specific mt76x02 code integrates through this register map. It also provides duplicate/variant aliases for MT76x0 and MT76x2 where hardware reused addresses differently.

## Risks
Any incorrect address or mask can cause device failure, hangs, regulatory/power mistakes, or security issues in key handling. Duplicate defines must remain intentional and documented by comments.

## Test/Build Signals
Build coverage is broad because every source file using registers includes it. Runtime validation is holistic: successful probe, DMA, TX/RX, MCU load, beaconing, DFS, and calibration all depend on correct definitions.
