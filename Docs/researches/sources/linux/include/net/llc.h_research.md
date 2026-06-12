# Research: sources/linux/include/net/llc.h

## Purpose
This header defines the core IEEE 802.2 LLC station/SAP interface shared by LLC receive dispatch, SAP registration, socket lookup, proc/sysctl setup, and Type 1 UI packet construction. It is the central public LLC networking header used by the rest of the LLC subsystem.

## Important APIs/data structures
- `struct llc_addr` stores an LSAP and MAC address pair.
- `struct llc_sap` represents a service access point with state, P/F bits, refcount, receive callback, local address, global SAP list node, socket hash tables, socket lock/count, and RCU cleanup.
- Socket lookup hash helpers are `llc_sk_dev_hash`, `llc_sk_laddr_hashfn`, and `llc_sk_laddr_hash`.
- Dispatch constants are `LLC_DEST_INVALID`, `LLC_DEST_SAP`, and `LLC_DEST_CONN`.
- Core APIs include `llc_rcv`, `llc_mac_hdr_init`, `llc_add_pack`, `llc_remove_pack`, `llc_set_station_handler`, `llc_sap_open`, `llc_sap_close`, `llc_sap_find`, `llc_build_and_send_ui_pkt`, `llc_sap_handler`, `llc_conn_handler`, `llc_station_init`, and `llc_station_exit`.
- Reference helpers are `llc_sap_hold`, `llc_sap_hold_safe`, and `llc_sap_put`.
- Optional setup APIs are `llc_proc_init/exit` and `llc_sysctl_init/exit`, with timeout sysctls declared under `CONFIG_SYSCTL`.

## Control flow
Packet ingress enters through `llc_rcv`, which classifies received LLC PDUs and dispatches them to registered Type 1 SAP handling, Type 2 connection handling, or station-level handling. SAPs are opened with `llc_sap_open`, placed on `llc_sap_list`, referenced while in use, and closed when the final reference is dropped through `llc_sap_put`. Socket lookup under a SAP uses device and local-address hash buckets guarded by SAP socket locking and RCU-aware lists.

## Dependencies
The file depends on kernel list, hash, jhash, refcount, spinlock, RCU nulls hlist, Ethernet address sizing, and forward declarations for `net_device`, `packet_type`, and `sk_buff`. Optional procfs and sysctl support depend on `CONFIG_PROC_FS` and `CONFIG_SYSCTL`.

## Integration points
Other LLC headers and source files use `struct llc_sap` as the parent object for connection sockets and Type 1 service delivery. External protocol users register SAP receive functions through `llc_sap_open`, send UI frames with `llc_build_and_send_ui_pkt`, and rely on `llc_add_pack`/`llc_remove_pack` plus station handlers for PDU dispatch.

## Risks
SAP lifetime is refcounted and RCU-managed; missed holds or premature puts can produce use-after-free during receive or socket lookup. Hashing local addresses only hashes the MAC field, so lookup code must also compare LSAP and network namespace/device state elsewhere. Optional sysctl timeout globals are externally visible and affect LLC2 behavior, so invalid values can destabilize connection timers.

## Test/build signals
Build coverage should include configurations with and without procfs/sysctl. Runtime signals include SAP open/find/close reference balance, UI packet send and receive, device and local-address socket hash lookup, station init/exit, and LLC receive dispatch to SAP versus connection handlers.
