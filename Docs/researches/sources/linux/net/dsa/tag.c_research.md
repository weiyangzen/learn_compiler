# Research: sources/linux/net/dsa/tag.c

## Purpose
This file implements the DSA tag-driver registry and the central receive path for frames arriving on DSA conduit devices.

## Important APIs and Data Structures
`dsa_pack_type` is the packet handler registered for `ETH_P_XDSA`. The tag-driver registry is `dsa_tag_drivers_list` protected by `dsa_tag_drivers_lock`, with entries of `struct dsa_tag_driver`. Exported APIs include `dsa_tag_drivers_register()`, `dsa_tag_drivers_unregister()`, `dsa_tag_driver_get_by_name()`, `dsa_tag_driver_get_by_id()`, and `dsa_tag_driver_put()`.

## Control Flow
`dsa_switch_rcv()` receives packets from conduit devices. It drops packets when `dev->dsa_ptr` is absent, unshares the skb, handles hardware port-mux metadata by mapping the port ID to a DSA user netdev, or calls the active CPU-port tagger `rcv()` method. It then restores Ethernet header context, sets packet type/protocol, handles packets injected directly to upper devices, optionally performs software VLAN untagging, updates software RX stats, optionally defers delivery for hardware RX timestamping, and finally submits to GRO cells.

The registry functions add/remove tag drivers under a mutex. Lookup by name or ID requests module autoload using `dsa_tag:` aliases, finds a registered driver, and takes a module reference with `try_module_get()`. `dsa_tag_driver_put()` releases that module reference.

## Dependencies
The file depends on netdevice packet handlers, skb helpers, PTP classification, metadata destinations, DSA user helpers, and tagger operations from `struct dsa_device_ops`.

## Integration Points
`dsa.c` registers `dsa_pack_type` during module init. Tagger modules use macros from `tag.h` to call the registry. `dsa.c` and `conduit.c` look up taggers by ID/name and store the chosen ops on CPU ports. User receive delivery goes through GRO cells owned by DSA user netdev private data.

## Risks
The receive path relies on `dev->dsa_ptr` being published/cleared with barriers in conduit setup/teardown. Tagger `rcv()` implementations must return a valid skb with `skb->dev` set to a DSA user or intended upper device. Module reference management is required for active taggers; missed puts leak module refs, while early puts could unload a tagger in use.

## Test and Build Signals
Runtime signals include successful `ETH_P_XDSA` packet dispatch, correct user netdev RX stats, GRO delivery, PTP timestamp deferral when supported, tagger module autoload by name or ID, and clean tagger registration/unregistration.
