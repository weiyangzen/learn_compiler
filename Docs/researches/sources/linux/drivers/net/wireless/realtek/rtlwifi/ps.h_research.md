# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/ps.h

## Purpose
`ps.h` declares the rtlwifi power-save API used by core, transport, and RX paths.

## Important APIs/Data Structures
- `MAX_SW_LPS_SLEEP_INTV` caps software LPS sleep duration in beacon intervals.
- Prototypes expose NIC enable/disable, IPS on/off and work callback, LPS enter/leave, PS mode setting, SW LPS beacon/work/RF helpers, P2P power-save command handling, P2P frame inspection, and LPS change work.

## Control Flow
The header has no runtime flow. It defines the callable surface implemented by `ps.c`.

## Dependencies
The declarations reference `struct ieee80211_hw` and `struct work_struct` and rely on the rtlwifi/mac80211 include environment.

## Integration Points
- `core.c` uses these APIs from mac80211 callbacks for idle, PS, scan, suspend, stop, and link changes.
- `pci.c` uses LPS leave on traffic and invokes the LPS work callback initialized in PCI setup.
- RX paths call SW LPS and P2P frame parsers.

## Risks
- The public API mixes may-block and scheduled-work variants; callers must choose correctly for atomic versus sleepable contexts.
- P2P and SW LPS helpers accept raw frame data and length, so callers must pass complete 802.11 frames with FCS assumptions matching `ps.c`.

## Test/Build Signals
- Compile errors here indicate drift between power-save callers and `ps.c`.
- Runtime validation is indirect through stable IPS/LPS/P2P behavior.
