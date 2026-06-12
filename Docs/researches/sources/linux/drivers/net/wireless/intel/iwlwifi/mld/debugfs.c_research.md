# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/debugfs.c

## Purpose
This file creates MLD debugfs controls for firmware debug actions, packet injection, HE sniffer configuration, TAS status reporting, Wi-Fi 6E DSM status, thermal CTDP controls, per-vif power/beacon/low-latency/TWT/MLO-scan controls, AP beacon IE injection, and per-station rate/TLC debugging.

## Important APIs/data structures
Public registration functions are `iwl_mld_add_debugfs_files()`, `iwl_mld_add_vif_debugfs()`, `iwl_mld_add_link_debugfs()`, and `iwl_mld_add_link_sta_debugfs()`. Internals use debugfs file operation macros from `debugfs.h`, firmware command wrappers, DHC command/response structures, TAS response formatting, and per-vif/link-sta private data.

## Control flow
Top-level debugfs files are created under the driver directory and include writes for NMI, restart, echo, monitor clear, packet injection, optional CTDP, and reads for TAS/6E. VIF debugfs adds power/beacon-filter controls for station mode, AP beacon injection/restore for AP mode, low latency, TWT commands, and internal MLO scan control. Link-station debugfs adds fixed rate and TLC DHC controls. Most operations reject access when firmware is stopped or in D3. Many write paths parse textual input, convert it to firmware command payloads, and submit synchronous commands under wiphy-locked wrappers.

## Dependencies
The file depends on debugfs, wiphy-locked debugfs helpers, MLD command sending, RX injection path, firmware debug/runtime structures, DMI, hex parsing, AP helpers, scan, power, TLC, thermal when enabled, and firmware API headers for RS/DHC/RFI.

## Integration points
MLD initialization calls top-level registration, mac80211 vif/link/link-sta debugfs hooks call the per-object registration functions, and debugfs entries invoke existing AP, power, scan, TLC, RX, thermal, and firmware debug functions.

## Risks
Debugfs write parsing is user-controlled and reaches firmware commands or RX injection, so length checks and disabled-firmware checks are important. Beacon IE injection modifies `extra_beacon_tailroom` and blocks normal beacon updates while active. TAS formatting assumes response version and size. Symlink creation depends on debugfs path layout.

## Test/build signals
Signals include debugfs file presence under expected directories, successful guarded writes while firmware is running, `-EIO` while stopped/D3, valid TAS output, packet injection rejecting malformed hex, AP beacon injection/restore behavior, and optional thermal/PM files appearing only under matching configs.
