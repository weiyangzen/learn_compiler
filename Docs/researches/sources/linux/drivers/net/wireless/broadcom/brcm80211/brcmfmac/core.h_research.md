# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.h

## Purpose
Defines the central brcmfmac driver and interface state shared across bus, protocol, cfg80211, firmware event, feature, and netdev code.

## Important APIs/data structures
`struct brcmf_pub` is the driver instance: bus/protocol/wiphy/cfg80211 links, firmware version and MAC, interface arrays, protocol command mutex/buffer, event handler state, AMPDU reorder flows, feature and quirk bitmaps, revision info, notifiers, settings, bus-reset work, CLM version, vendor ops/data. `struct brcmf_if` represents each firmware/network interface with cfg80211/netdev links, work items, indexes, MAC, queue-stop reasons, 802.1X counters, IPv6 offload table, and firmware-error mode. `struct brcmf_rev_info`, `struct brcmf_ampdu_rx_reorder`, and `enum brcmf_netif_stop_reason` support diagnostics and data path control.

## Control flow
Other layers obtain `brcmf_pub` from bus or wiphy state and `brcmf_if` from netdev private data or `brcmf_get_ifp`. The header declares lifecycle, interface, RX/TX, flow-control, monitor, and bus-state functions implemented in `core.c`.

## Dependencies
Includes cfg80211 and `fweh.h`; uses Linux netdev, sk_buff, workqueue, mutex, spinlock, notifier, and waitqueue types.

## Integration points
Nearly every brcmfmac source includes this header. It is the contract for bus backends, firmware interface helpers, event handlers, features, debugfs, and vendor modules.

## Risks
`BRCMF_MAX_IFS`, command buffer sizes, and stop-reason bits are ABI-like within the driver. Adding fields to shared structs must respect initialization and teardown paths. `BRCMF_EXPORT_SYMBOL_GPL` changes behavior depending on built-in versus module configuration.

## Test/build signals
Compile validation comes from broad inclusion. Runtime validation appears as correct interface creation/removal, queue flow control, and stable cfg80211/netdev interactions.
