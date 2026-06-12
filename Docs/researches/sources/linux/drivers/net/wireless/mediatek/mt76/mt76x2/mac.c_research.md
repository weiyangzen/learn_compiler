# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/mac.c

## Purpose
MT76x2-specific MAC stop helper. It disables EDCCA/TXOP hold behavior, stops MAC TX/RX, waits for idle, and optionally forces BBP core resets if the MAC does not stop cleanly.

## Important APIs/Data Structures
Important API is `mt76x2_mac_stop`; `mt76x2_mac_resume` is the paired inline in `mac.h`. It uses `MT_TXOP_CTRL_CFG`, `MT_TXOP_HLDR_ET`, `MT_MAC_SYS_CTRL`, `MT_TX_RTS_CFG`, `MT_MAC_STATUS`, and BBP core reset bits.

## Control Flow
Stop clears EDCCA and TX40 block bits, writes MAC system control to zero, temporarily clears RTS retry limit, polls MAC status and BBP IBI state for idle up to 300 microsecond-scale iterations, then if requested toggles BBP core reset bits before restoring RTS config.

## Dependencies
Depends on mt76 register accessors, mt76x2 common header, and shared register definitions.

## Integration Points
Called by PCI stop, channel changes, hardware init, calibration, and watchdog/reset paths. It is the safe quiesce primitive before RF/channel/firmware operations.

## Risks
Force reset can disrupt in-flight state but is necessary for stuck hardware. Polling thresholds are hardware-specific; failing to stop before channel/power changes risks DMA/MAC corruption.

## Test/Build Signals
Build requires mt76x2 common symbols. Runtime signals include clean channel switches, no MAC stop failed side effects, and recovery from forced stop scenarios.
