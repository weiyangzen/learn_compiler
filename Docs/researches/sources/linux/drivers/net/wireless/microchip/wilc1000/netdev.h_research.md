# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/netdev.h

## Purpose
This header defines the central WILC1000 driver data model: per-wiphy core state, per-VIF state, cfg80211 private state, queue flow-control thresholds, supported channels/rates/ciphers, TCP ACK filtering structures, monitor private state, and netdev-facing public APIs.

## Important APIs/data structures
- `struct wilc` stores wiphy, bus operations, chip/firmware state, VIF list and SRCU, TX/RX queues, locks, completions, workqueue, buffers, firmware pointer, channels/rates/ciphers, and MAC address.
- `struct wilc_vif` stores interface index/type, netdev, BSSID, HIF driver, stats, timers, ACK filter, cfg80211 private state, list node, BSS pointer, and external auth params.
- `struct wilc_priv` stores wireless_dev, scan request, P2P remain-on-channel state, key caches, PMKID list, associated BSS, and scan mutex.
- Static arrays define 2.4 GHz channels, legacy rates, and cipher suites.
- Public prototypes expose frame delivery, management RX, cleanup, BSSID setting, and VIF creation.

## Control flow
The header has no executable flow. It defines the shared state used by cfg80211 callbacks, HIF commands, netdev operations, bus drivers, and monitor support. The `wilc_for_each_vif` macro wraps SRCU list iteration and establishes expected locking context for VIF traversal.

## Dependencies
It includes Linux TCP, IEEE 802.11, cfg80211, radiotap, ARP, GPIO, SRCU list, and Ethernet headers plus local `hif.h`, `wlan.h`, and `wlan_cfg.h`.

## Integration points
All WILC common source files include or depend on this header. It is the main integration contract between cfg80211, netdev, HIF, WLAN queue/config code, and bus transport implementations.

## Risks
Because this header defines shared structures, layout changes can affect private data allocation in `alloc_etherdev()`, cfg80211 wiphy private state, and bus/common interactions. Static channel/rate arrays are copied into `struct wilc`, so updates must keep array sizes and supported-band setup in sync. SRCU VIF iteration must be paired with correct locking.

## Test/build signals
Build validation requires all WILC objects to agree on structure fields and prototypes. Runtime signals include correct VIF enumeration, two-interface support, cfg80211 band/rate exposure, TX queue flow control, and stable cleanup of workqueues, SRCU, and netdevs.
