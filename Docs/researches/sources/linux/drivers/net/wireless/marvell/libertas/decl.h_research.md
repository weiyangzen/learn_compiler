# Research: sources/linux/drivers/net/wireless/marvell/libertas/decl.h

## Purpose
This header centralizes cross-file Libertas declarations for firmware tables, firmware callbacks, ethtool ops, TX/RX entry points, card lifecycle, interface control, multicast, suspend/resume, events, firmware loading, and utility conversion functions.

## Important APIs/Data Structures
`struct lbs_fw_table` maps a bus-specific model id to helper and main firmware filenames. `typedef lbs_fw_cb` defines the asynchronous firmware load callback signature.

Declarations cover `lbs_ethtool_ops`, TX/RX functions, `lbs_add_card`, `lbs_remove_card`, `lbs_start_card`, `lbs_stop_card`, `lbs_host_to_card_done`, interface start/stop/type functions, radiotap support, MAC address and multicast updates, suspend/resume, event queueing/command response notification, firmware rate conversion, and synchronous/asynchronous firmware loading.

## Control Flow
The header has no executable flow. It describes the common Libertas lifecycle: bus drivers add a card, load firmware, start the card/interface, pass TX/RX and events through common handlers, then stop and remove the card. Firmware loading can be synchronous or asynchronous through the declared APIs.

## Dependencies
It includes netdevice, firmware, and nl80211 headers and forward-declares several driver and networking structures. Implementations are distributed across common Libertas source files and bus transports.

## Integration Points
Nearly every Libertas source includes this header for shared declarations. Bus-specific drivers use it to integrate with common card lifecycle and firmware loading. Common files use it to call TX/RX, ethtool, event, and main lifecycle helpers without circular includes.

## Risks
As a broad declaration hub, it can mask ownership boundaries; stale prototypes here cause cross-file build failures. Firmware table entries require a NULL helper terminator, a convention documented only in the struct comment.

## Test/Build Signals
Build all Libertas objects and transports to catch prototype drift. Firmware loading tests should exercise table iteration, model filtering, one-stage helper-only firmware, two-stage helper/main firmware, and async completion callbacks.
