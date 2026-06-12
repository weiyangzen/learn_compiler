# Research: sources/linux/drivers/net/usb/cdc_ncm.c

## Purpose
This file implements CDC NCM support for `usbnet` and provides shared helpers used by MBIM. It binds CDC NCM functions, negotiates NTB parameters, exposes sysfs and ethtool statistics, aggregates multiple Ethernet frames into NCM NTBs for TX, splits NTBs into skbs for RX, tracks link notifications, and handles device quirks such as ZLP behavior, Apple tethering, WWAN flags, and NDP placement.

## Important APIs/Data Structures
The main state is `struct cdc_ncm_ctx`, stored in `dev->data[0]`. It owns control/data interfaces, parsed CDC Ethernet/NCM/MBIM descriptors, NTB format and sizing parameters, RX/TX sequence numbers, TX aggregation state, delayed NDP storage, an hrtimer, tasklet, spinlock, and private stats. `cdc_ncm_stats` defines ethtool stat strings and offsets.

Important exported APIs include `cdc_ncm_bind_common()`, `cdc_ncm_unbind()`, `cdc_ncm_select_altsetting()`, `cdc_ncm_fill_tx_frame()`, `cdc_ncm_tx_fixup()`, `cdc_ncm_rx_verify_nth16/32()`, `cdc_ncm_rx_verify_ndp16/32()`, `cdc_ncm_rx_fixup()`, and `cdc_ncm_change_mtu()`. Sysfs attributes expose adjustable and read-only NTB parameters such as `rx_max`, `tx_max`, `tx_timer_usecs`, `min_tx_pkt`, and `ndp_to_end`.

## Control Flow
`cdc_ncm_bind_common()` allocates and initializes context, parses descriptors, locates or infers the data interface, claims it, optionally toggles data altsettings, initializes device NTB settings, configures endpoints, reads the MAC address, performs NCM setup, allocates delayed-NDP storage for quirked devices, installs ethtool ops, sysfs groups, netdev ops, and max MTU. `cdc_ncm_bind()` rejects MBIM-preferred altsettings and calls the common binder for standard NCM.

TX enters `cdc_ncm_tx_fixup()`, locks the context, and calls `cdc_ncm_fill_tx_frame()`. That function creates NTH16/NTH32 headers, allocates NDP tables, aligns datagrams, packs multiple skbs, stores overflow packets for the next NTB, starts a timer for partial aggregation, optionally moves NDP to the end, pads full-size NTBs, and adjusts usbnet TX stats to count payload bytes. RX verifies NTH and NDP structures, rejects bad signatures or out-of-bounds datagrams, returns each Ethernet frame through `usbnet_skb_return()`, and walks chained NDPs with a loop bound to avoid infinite loops.

## Dependencies
The file depends on `usbnet`, USB CDC NCM descriptor definitions, MII/ethtool helpers, sysfs device attributes, timers/tasklets/spinlocks, skb allocation and alignment APIs, and generic CDC Ethernet packet filter updates from `cdc_ether.c`.

## Integration Points
The module registers `cdc_ncm_driver` with generic `usbnet` probe/disconnect and PM callbacks. Its exported helpers are used by `cdc_mbim.c`. Device matching distinguishes generic NCM, Apple private/tethering interfaces, DisplayLink ZLP devices, and WWAN/no-ARP vendor entries.

## Risks
NTB parsing is security-sensitive because USB devices supply offsets, lengths, signatures, and chain pointers. TX aggregation has complex state involving timers, remainder skbs, low-memory fallback, padding, and delayed NDP storage. Parameter negotiation and sysfs writes must keep device limits, NTB modulus/remainder, and MTU coherent. Dual NCM/MBIM altsetting selection can shift ownership between modules. Notification storms are partially mitigated for RTL8156-like devices by suppressing unchanged carrier updates.

## Test/Build Signals
Build signals include exported symbols for MBIM and successful compilation of sysfs/ethtool hooks. Runtime signals include generic NCM probe, MAC address fetch, `rx_max`/`tx_max` sysfs reads and writes, MTU changes, aggregated TX with timeout flushes, RX with multiple datagrams and chained NDPs, link and speed notifications, Apple tethering matches, DisplayLink ZLP behavior, and MBIM preference behavior on dual-mode devices.
