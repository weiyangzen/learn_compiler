# Research: sources/linux/drivers/s390/net/qeth_l3_sys.c

## Purpose
This file defines qeth L3-specific sysfs attributes. It exposes routing mode, IQD sniffer mode, HSUID, IP address takeover configuration, VIPA addresses, and RXIP addresses to user space.

## Important APIs/Data Structures
- `qeth_l3_attr_groups[]` exports all L3 sysfs groups.
- Base attributes include `route4`, `route6`, `sniffer`, and `hsuid`.
- The `ipa_takeover` group exposes `enable`, `invert4`, `add4`, `del4`, `invert6`, `add6`, and `del6`.
- The `vipa` and `rxip` groups expose add/delete and list operations for IPv4 and IPv6 addresses.
- `QETH_DEVICE_ATTR()` creates attributes whose sysfs filename differs from the C identifier.

## Control Flow
Route store handlers parse user strings into routing types, update cached route state, and call the L3 routing helper if hardware is reachable. Sniffer mode is IQD-only and can be enabled only while down, after checking SSQD capability and resizing the input buffer pool. HSUID writes are IQD-only, down-state-only, mutually exclusive with sniffer, and configure or disable command queue mode before updating the EBCDIC HSUID-backed link-local address.

IPATO handlers parse `address/mask` strings, allocate or delete `struct qeth_ipato_entry` objects, and call L3 IPATO helpers. Invert and enable handlers update flags under `card->ip_lock` and refresh takeover state. VIPA and RXIP handlers parse IPv4 or IPv6 addresses and call `qeth_l3_modify_rxip_vipa()`, with RXIP rejecting multicast addresses. List handlers walk `card->ip_htable` or `card->ipato.entries` under `card->ip_lock` and format matching entries.

## Dependencies
The file depends on Linux sysfs/device APIs, IP address parsers `in4_pton()` and `in6_pton()`, EBCDIC conversion helpers, and qeth L3 declarations from `qeth_l3.h`. It calls L3 main helpers for routing, HSUID, IPATO, VIPA, and RXIP operations.

## Integration Points
`qeth_l3_attr_groups[]` is attached by L3 device setup. The sysfs controls feed directly into address programming and routing logic in `qeth_l3_main.c`. HSUID interacts with command queue configuration and the netdevice permanent address. IPATO configuration affects normal-address takeover flags applied during address registration.

## Risks
Most attributes alter state that may also be driven by netdevice address notifiers, so locking with `card->ip_lock` and `card->conf_mutex` matters. HSUID handling includes ASCII/EBCDIC conversion and an eight-character fixed-width field, which can produce subtle formatting issues. IPATO parsing mutates the input buffer by terminating at `/`, so callers must pass a writable sysfs buffer. RXIP multicast rejection is necessary because the hardware path does not support multicast RXIP entries.

## Test/Build Signals
Build signals include successful compilation with L3 helper prototypes and sysfs attribute declarations. Runtime checks include route string parsing and rollback on hardware failure, down-state rejection for sniffer and HSUID, IPATO add/delete/list and invert behavior for IPv4 and IPv6, VIPA/RXIP add/delete/list behavior, multicast RXIP rejection, and expected `n/a` or errno-style failures for unsupported hardware modes.
