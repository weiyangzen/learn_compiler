# Research: sources/linux/drivers/net/wireless/ath/ath11k/core.h

## Purpose
`core.h` is the primary shared state and API header for ath11k. It aggregates subsystem headers, defines core enums/constants, declares key driver structures (`ath11k_base`, `ath11k`, `ath11k_vif`, `ath11k_sta`, pdev/capability/stat structures), and exposes core lifecycle, firmware, PM, and recovery functions.

## Important APIs and data structures
- Enums cover hardware revisions, firmware modes, bus-independent device flags, scan/11d/radio states, crypto modes, supported bandwidths, PM policy, and statistics categories.
- `struct ath11k_base` is the SoC-level object containing QMI/WMI/HTC/DP/CE/HAL, HIF ops, firmware/coredump state, hardware params, radio pdev array, IRQ groups, workqueues, completions, recovery flags, DBR capabilities, and bus-private storage.
- `struct ath11k` is the per-radio object containing mac80211 state, scan/channel/regulatory work, locks, completions, datapath/radio stats, debug/spectral/CFR/thermal children, and station/vdev bookkeeping.
- `struct ath11k_vif` and `struct ath11k_sta` are mac80211 private objects for virtual interface and station state.
- Inline helpers convert skb/vif/sta private data, map MAC IDs to radios, build firmware paths, stringify scan states, and stringify bus type.
- Function declarations expose core init/deinit/allocation, firmware/board/regdb loading, suspend/resume, recovery preparation, halt, and PM notifier cleanup.

## Control flow
The header defines the object graph used by the implementation: bus code owns an `ath11k_base`, core creates per-radio `ath11k` instances, mac80211 embeds `ath11k_vif` and `ath11k_sta`, and subsystems attach state under these objects. Inline helpers are used throughout fast paths to recover ath11k-private objects from kernel/mac80211 containers and to construct firmware paths consistently.

## Dependencies
`core.h` includes Linux interrupt, firmware, DMI, OF, rhashtable, suspend, and bitfield headers plus most ath11k subsystem headers: QMI, HTC, WMI, HAL, DP, CE, MAC, HW, regulatory, thermal, direct-buffer ring, spectral, WoW, firmware, coredump, and CFR. This makes it central but also high-cost to include.

## Integration points
All files in this work item either include `core.h` directly or depend on structures it defines. `ahb.c` stores bus-private data after `ath11k_base`. `ce.c` uses `ath11k_base::ce`, flags, and hardware params. `dbring.c` uses `ath11k::ab`, pdev indices, DBR caps, and active pdev RCU state. `cfr.c` stores per-radio CFR state inside `struct ath11k`.

## Risks
Because this header is a central ABI within the driver, adding fields or includes can increase rebuild scope and create hidden dependency cycles. Many fields are protected by specific locks, completions, or RCU rules; misuse outside those contracts risks races. Optional fields under config guards require matching stubs and call-site guards. Flexible or copied mac80211 structures, such as the `chanctx` copy in `ath11k_vif`, are explicitly noted as fragile.

## Test/build signals
Any change should compile a broad ath11k matrix with optional configs toggled. Runtime signals come indirectly through successful probe, mac80211 registration, station/vif operations, firmware stats collection, recovery, suspend/resume, debugfs, spectral, CFR, and coredump paths.
