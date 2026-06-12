# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/mac.h

## Purpose
MT76x2 MAC helper header. It declares the chip-specific MAC stop function and defines the simple MAC resume inline.

## Important APIs/Data Structures
Important APIs are `mt76x2_mac_stop` and `mt76x2_mac_resume`. The resume inline writes `MT_MAC_SYS_CTRL_ENABLE_TX | MT_MAC_SYS_CTRL_ENABLE_RX` to `MT_MAC_SYS_CTRL`.

## Control Flow
No standalone flow. Channel, calibration, start, and reset paths call stop/resume around operations that require MAC quiescence.

## Dependencies
Depends on `mt76x2.h`, shared register definitions, and mt76 register write helpers.

## Integration Points
Included by mt76x2 headers and PCI/PHY/init code. It is the chip-specific counterpart to shared `mt76x02_mac_start`.

## Risks
Resume is intentionally minimal; callers must ensure DMA/filters/calibration are already valid. Header include ordering is recursive but guarded.

## Test/Build Signals
Compile coverage comes from all mt76x2 consumers. Runtime evidence is successful MAC restart after channel changes and calibrations.
