# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_rpc.c

## Purpose

This file programs FBNIC receive parser/classifier resources. It manages RSS tables and hash masks, action TCAM rules, MAC destination TCAM entries, IP address TCAM entries, BMC traffic ownership, promiscuous/all-multicast rules, and recovery of valid classifier entries after firmware crash.

## Important APIs/Data Structures

- RSS helpers include `fbnic_reset_indir_tbl()`, `fbnic_rss_key_fill()`, `fbnic_rss_init_en_mask()`, `fbnic_flow_hash_2_rss_en_mask()`, `fbnic_rss_reinit()`, `fbnic_rss_reinit_hw()`, and `fbnic_rss_disable_hw()`.
- BMC integration is handled by `fbnic_bmc_rpc_init()`, `fbnic_bmc_rpc_all_multi_config()`, and `fbnic_bmc_rpc_check()`.
- MAC filter helpers include `__fbnic_uc_sync()`, `__fbnic_mc_sync()`, `__fbnic_xc_unsync()`, `fbnic_promisc_sync()`, `fbnic_sift_macda()`, and `fbnic_write_macda()`.
- IP filter helpers include `__fbnic_ip4_sync()`, `__fbnic_ip6_sync()`, `__fbnic_ip_unsync()`, and `fbnic_write_ip_addr()`.
- Action rule helpers include `fbnic_write_rules()`, `fbnic_clear_rules()`, `fbnic_write_tce_tcam()`, and `fbnic_rpc_reset_valid_entries()`.

## Control Flow

RSS initialization sets default indirection, random key material, and flow hash masks. Hardware reinit writes both RSS tables, the RSS key, default drop actions, and enables RPC/RMI. `fbnic_rss_reinit()` creates action TCAM entries for unicast and xcast flow classes, including BMC destinations and timestamp-enable bits according to the netdev hardware timestamp filter.

Receive-mode changes from `fbnic_netdev.c` synchronize MACDA entries, then write action rules, MACDA entries, and TCE TCAM entries. MACDA entries use a TCAM state machine where disabled entries become add/update entries, writes mark them valid, and deletes invalidate and clear state. BMC paths reserve low MACDA/action table entries and may request firmware MACDA sync after host-side changes.

IP sync helpers insert IPv4 and IPv6 prefix entries with ordering constraints so broader masks do not make later entries unreachable. `fbnic_write_ip_addr()` flushes pending updates across source, destination, and outer source/destination TCAM banks.

## Dependencies

The file depends on Linux etherdevice, ethtool RX hash definitions, IPv6 helpers, and driver-local `fbnic.h`, firmware capability state, `fbnic_netdev.h`, and `fbnic_rpc.h`. It writes CSR tables through `wr32()` and uses many register constants from the shared CSR definitions.

## Integration Points

- Netdev allocation initializes RSS defaults through this file.
- Netdev open initializes BMC RPC state and RSS hardware.
- Receive-mode changes call MACDA, action, and TCE write helpers.
- Timestamp filter changes trigger RSS/rule reinitialization.
- PCI service and firmware crash recovery call BMC checks and `fbnic_rpc_reset_valid_entries()`.

## Risks

- Host and BMC share constrained TCAM resources. Incorrect boundary handling can route BMC traffic to host, host traffic to BMC, or drop broadcast/multicast traffic.
- RSS action table offsets reserve entries for BMC and RSS; changes to constants must preserve the compile-time assumptions.
- Prefix ordering in IP TCAM insertion is subtle because masks are stored inverted for hardware.
- Hardware write ordering depends on clearing/writing value words before setting validate bits and on flushing before validation.

## Test/Build Signals

- Build should catch table-size assumption failures through `BUILD_BUG_ON()` in RSS setup.
- Runtime tests should cover RSS key/indirection programming, multicast list overflow, BMC present/absent modes, all-multicast, promiscuous, firmware-requested BMC TCAM reinit, and hardware timestamp filter transitions.
- Recovery tests should simulate firmware crash and verify valid action/MACDA entries are cleared and rewritten without losing required BMC rules.
