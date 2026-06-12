# Research: sources/linux/net/llc/llc_output.c

## Purpose
`llc_output.c` implements the minimal LLC output helpers for building MAC headers and sending connectionless UI frames from an opened SAP.

## Important APIs/data structures
- `llc_mac_hdr_init()` fills a device MAC header for Ethernet and loopback devices using `ETH_P_802_2`.
- `llc_build_and_send_ui_pkt()` initializes a U-format UI command, adds a MAC header, and queues the skb for transmit.
- The functions operate on `struct sk_buff`, `struct llc_sap`, and device address fields.

## Control flow
For UI send, the skb is first given an LLC U header with local SAP as SSAP and caller-provided DSAP, then initialized as a UI command. The MAC header is built with the device address as source and caller destination MAC. If header construction succeeds, `dev_queue_xmit()` owns the skb; otherwise the helper frees it and returns the error.

## Dependencies
The file depends on ARP hardware type constants, netdevice hard-header construction, skb APIs, export symbols, LLC SAP definitions, and PDU header builders.

## Integration points
Upper layers and SAP actions use `llc_mac_hdr_init()` as the common MAC-header constructor. Connectionless callers use `llc_build_and_send_ui_pkt()` directly, while SAP action code performs similar XID/TEST/UI transmission through the same MAC helper.

## Risks
Only Ethernet and loopback devices are accepted; other device types return `-EINVAL` and consume the skb in the UI helper. Callers must have reserved enough headroom for LLC and MAC headers before calling. The function assumes `skb->dev` is set and valid.

## Test/build signals
Build signals include exported symbols resolving for SAP and upper-layer users. Runtime signals should cover UI transmit on Ethernet and loopback devices, unsupported device rejection, correct DSAP/SSAP command encoding, skb free on header failure, and successful handoff to `dev_queue_xmit()`.
