# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.c

## Purpose
Implements the central brcmfmac driver lifecycle and network-device data path. It allocates driver state, attaches firmware/vendor/protocol/event/cfg80211 layers, registers netdevs, handles TX/RX frames, maintains interfaces, and coordinates detach/reset/coredump behavior.

## Important APIs/data structures
Public functions include `brcmf_alloc`, `brcmf_attach`, `brcmf_detach`, `brcmf_free`, `brcmf_add_if`, `brcmf_remove_interface`, `brcmf_net_attach`, `brcmf_net_detach`, `brcmf_netif_rx`, `brcmf_rx_frame`, `brcmf_rx_event`, `brcmf_txfinalize`, `brcmf_bus_change_state`, and `brcmf_core_init/exit`. Uses `struct brcmf_pub` and `struct brcmf_if` from `core.h`, plus netdev ops for primary, monitor, and P2P interfaces.

## Control flow
`brcmf_alloc` creates a wiphy and driver private state. `brcmf_attach` initializes interface mapping, attaches vendor/protocol/FWEH layers, registers core event handlers, lets vendor code adjust cfg80211 ops, and runs `brcmf_bus_started`. Bus-started creates `wlan%d`, marks bus up, runs bus preinit and common firmware preinit, attaches features/protocol/cfg80211/netdevs, registers IP notifiers, and populates debugfs. TX validates bus state, filters IAPP when disabled, ensures headroom, tracks 802.1X, classifies priority, and queues through protocol. RX pulls protocol headers, handles reorder/events, and passes packets to netif. Detach reverses notifiers, interfaces, bus, FWEH, protocol, monitor, cfg80211, P2P, and vendor layers.

## Dependencies
Uses Linux netdev/cfg80211/rtnetlink/IP notifier APIs, `bus.h`, `fwvid.h`, `debug.h`, `fwil.h`, `feature.h`, `proto.h`, `pcie.h`, `p2p.h`, `pno.h`, and `common.h`.

## Integration points
This is the driver hub between bus backends, firmware control, cfg80211, protocol framing, firmware events, feature probing, debugfs, and Linux networking.

## Risks
Attach/detach ordering is fragile, especially when partial failures occur. Interface index to BSS mapping must remain synchronized with firmware IF events. Flow-control bits, 802.1X pending counts, and notifier-driven ARP/ND offload updates are concurrency-sensitive. The snapshot contains duplicate lines/braces in several functions, a strong build-failure signal.

## Test/build signals
Kernel build for all enabled bus configs is required. Runtime signs include successful wiphy/netdev registration, firmware version/debugfs entries, TX/RX traffic, event handling, IP offload updates, firmware crash coredumps, and clean unload.
