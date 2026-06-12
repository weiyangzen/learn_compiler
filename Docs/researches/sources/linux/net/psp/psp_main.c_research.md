# Research: sources/linux/net/psp/psp_main.c

## Purpose

`psp_main.c` implements PSP device registration/lifetime, PSP key sizing, packet encapsulation, packet receive decapsulation, and subsystem initialization of the PSP generic netlink family.

## Important APIs and Data Structures

The file defines global `DEFINE_XARRAY_ALLOC1(psp_devs)` and `psp_devs_lock`. Public driver-facing APIs include `psp_dev_create()`, `psp_dev_unregister()`, `psp_key_size()`, `psp_dev_encapsulate()`, and `psp_dev_rcv()`. Internal helpers include `psp_dev_check_access()`, `psp_dev_free()`, and `psp_write_headers()`.

## Control Flow

`psp_dev_create()` validates required driver callbacks/capabilities, allocates a `psp_dev`, initializes locks/lists/refcount, allocates an ID from the xarray, sends a netlink add notification, and publishes the device through `netdev->psp_dev` under RCU. Unregister marks the xarray slot `NULL`, notifies deletion, moves associations to stale state, deletes TX keys, clears the netdevice RCU pointer, nulls ops/private data, and drops the final registration ref. `psp_dev_encapsulate()` grows skb headroom, shifts L2/L3/L4 headers, changes IPv4/IPv6 outer protocol to UDP, sets inner metadata, and writes UDP+PSP headers. `psp_dev_rcv()` validates Ethernet/IP/IPv6 UDP PSP packets, records PSP metadata in an skb extension, restores the inner next header and length, strips UDP+PSP headers and optional ICV, and returns status.

## Dependencies

The file depends on netdevice PSP pointers, xarray, RCU, generic netlink family from `psp-nl-gen.c`, public PSP UAPI/header types, UDP/IP/IPv6 header helpers, skb extensions, and driver callbacks in `struct psp_dev_ops`.

## Integration Points

Drivers call PSP device create/unregister and packet encapsulation/receive helpers. Netlink code uses the global device registry and notifications. Socket association code tracks active/previous/stale associations on each device.

## Risks

Lifetime is the highest risk: xarray IDs are kept reserved as `NULL` during unregister until final free to avoid ID reuse while refs exist. Encapsulation mutates packet headers in place and must handle headroom, checksums, protocol lengths, and unsupported L3 protocols exactly. Receive assumes authentication was already performed by the caller and rejects malformed PSP/UDP/IP layout; `CHECKSUM_COMPLETE` is explicitly unsupported.

## Test and Build Signals

Tests should register a fake PSP-capable netdevice, verify netlink add/delete notifications, race lookup with unregister, validate key sizes for all versions, encapsulate IPv4 and IPv6 TCP skbs, decapsulate valid PSP packets with/without ICV stripping, and reject malformed protocols, header lengths, and missing skb extension allocation.
