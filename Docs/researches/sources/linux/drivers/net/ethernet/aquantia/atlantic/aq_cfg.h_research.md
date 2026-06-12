# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_cfg.h

## Purpose
Centralizes default configuration constants for the Atlantic driver: queues, traffic classes, descriptors, interrupt moderation, frame limits, RSS, timers, flow control, WoL, speed, MTU, and module metadata.

## Important APIs/Data Structures
This header exports macros only. Important groups include `AQ_CFG_VECS_DEF/MAX`, `AQ_CFG_TCS_DEF/MAX`, descriptor defaults, `AQ_CFG_INTERRUPT_MODERATION_*`, TX/RX frame maxima, RX refill/page settings, RSS indirection/hash sizes, PCI MSI-X and port counts, service/polling intervals, SKB fragment budget, flow-control and WoL defaults, autoneg/speed/MTU defaults, and `AQ_CFG_DRV_*` strings.

## Control Flow
There is no executable control flow. Runtime control is indirect: allocation sizes, queue counts, XDP MTU checks, ethtool ring/coalesce limits, service timers, and module metadata are initialized elsewhere from these constants.

## Dependencies
Uses kernel symbols/macros such as `HZ` and `WAKE_MAGIC`, and depends conceptually on Atlantic hardware limits encoded in adjacent hardware capability structures.

## Integration Points
Included via `aq_common.h` and directly/indirectly by most Atlantic files. `aq_main.c` uses driver strings for module metadata; `aq_ethtool.c` and `aq_main.c` use frame, interrupt, and RSS constants; ring/vector/NIC layers use descriptor and queue limits.

## Risks
Changing defaults affects memory use, interrupt behavior, XDP compatibility, and queue layout across the whole driver. `AQ_CFG_RX_FRAME_MAX` is specifically used to reject single-buffer XDP configurations with oversized MTUs.

## Test/Build Signals
Compilation checks macro availability. Runtime validation includes successful netdev allocation with expected queue count, ethtool coalesce/ring limits, XDP attach behavior, and module metadata showing the configured driver name and description.
