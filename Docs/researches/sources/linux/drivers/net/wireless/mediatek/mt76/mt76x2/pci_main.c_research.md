# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/pci_main.c

## Purpose
MT76x2 PCIe mac80211 operations implementation. It starts/stops the device, handles channel and configuration changes, antenna selection, and exposes the `mt76x2_ops` callbacks table.

## Important APIs/Data Structures
Important APIs are `mt76x2_ops`, `mt76x2e_set_channel`, `mt76x2_config`, `mt76x2_start`, `mt76x2_stop`, and `mt76x2_set_antenna`. It reuses many shared mt76x02 callbacks for TX, interfaces, keys, AMPDU, BSS changes, survey, RTS, coverage, and reconfig completion.

## Control Flow
Start enables MAC, starts PHY/radio, schedules MAC and watchdog work, and marks running. Stop clears running and stops hardware. Channel set disables beacon/DFS tasklets, stops MAC, programs PHY channel, resets channel counters, initializes DFS, resumes MAC, and re-enables tasklets. Config updates monitor-mode filter and txpower/SAR-constrained power under mutex.

## Dependencies
Depends on mac80211 operation types, shared mt76x02 utility/MAC/DFS helpers, mt76x2 PHY/MAC/stop helpers, and mt76 core survey/power functions.

## Integration Points
The ops table is passed to `mt76_alloc_device` in PCI probe, making this file the mac80211 control surface for MT76x2E.

## Risks
The monitor filter condition is subtle and directly changes promiscuous reception. Channel changes must serialize tasklets and MAC stop/resume to avoid beacon/DFS races. Antenna masks are limited to 1, 2, or both chains.

## Test/Build Signals
Build requires mac80211 and shared callback symbols. Runtime signals include successful `ip link set up`, channel switching, txpower updates, monitor mode behavior, antenna configuration, and watchdog scheduling.
