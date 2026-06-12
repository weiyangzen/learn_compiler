# Research: sources/linux/net/llc/llc_core.c

## Purpose
`llc_core.c` provides the minimal LLC module core: global SAP registration, SAP allocation/lifetime, packet-type registration for 802.2 frames, and exported entry points for upper protocols to open or close an LLC SAP.

## Important APIs/data structures
- `LIST_HEAD(llc_sap_list)` is the global RCU-protected SAP list exported to other LLC code.
- `llc_sap_alloc()` initializes a SAP, its socket lock, local-address hash buckets, active state, and reference count.
- `llc_sap_find()` performs RCU lookup by LSAP and safely takes a reference.
- `llc_sap_open()` creates a unique SAP, assigns its LSAP and optional receive callback, and publishes it on the global list.
- `llc_sap_close()` removes a SAP from the list and frees it through RCU.
- `llc_packet_type` registers `llc_rcv` for `ETH_P_802_2`.

## Control flow
Module init calls `dev_add_pack()` so incoming 802.2 packets enter `llc_rcv()`. Upper layers call `llc_sap_open()` to reserve a SAP and optionally install a lightweight receive callback. Receive-side lookup takes a reference with `llc_sap_find()`, and close removes the SAP from the list after warning if sockets remain.

## Dependencies
The file uses kernel module/init APIs, netdevice packet handlers, Ethernet protocol constants, RCU list operations, spinlocks, allocation helpers, and `net/llc.h` definitions for SAP layout and reference helpers.

## Integration points
`llc_input.c` depends on the registered packet handler and SAP lookup. `llc_sap.c`, `llc_conn.c`, and `llc_proc.c` iterate or use `llc_sap_list`. Upper-layer protocols depend on `llc_sap_open()`, `llc_sap_find()`, and `llc_sap_close()` through exported symbols.

## Risks
SAP list mutation is protected by `llc_sap_list_lock`, while readers use RCU and reference counts; any future changes must preserve that lifetime model. `llc_sap_close()` warns but does not otherwise repair a close with attached sockets. Allocation uses `GFP_ATOMIC`, so open can fail under pressure.

## Test/build signals
Build signals include successful module registration and exported symbols resolving for users. Runtime signals include loading/unloading the LLC module, opening duplicate and unique LSAPs, receiving an 802.2 frame through `llc_rcv()`, closing idle SAPs, and validating proc iteration over the SAP list after concurrent open/close.
