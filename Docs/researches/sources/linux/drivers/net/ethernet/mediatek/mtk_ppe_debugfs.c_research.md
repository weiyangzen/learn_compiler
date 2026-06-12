# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_ppe_debugfs.c

## Purpose

`mtk_ppe_debugfs.c` exposes PPE FOE table contents through debugfs. It provides human-readable dumps of all active entries or only bound entries, including state, packet type, original/new addresses, L2 metadata, raw `ib1`/`ib2`, and accounting counters.

## Important APIs/Data Structures

- `struct mtk_flow_addr_info` holds source/destination address pointers, optional ports, and an IPv6 flag for formatted printing.
- `mtk_foe_entry_state_str()` and `mtk_foe_pkt_type_str()` map FOE state/type values to short labels.
- `mtk_print_addr()` and `mtk_print_addr_info()` print IPv4/IPv6 endpoints into a `seq_file`.
- `mtk_ppe_debugfs_foe_show()` is the core iterator over `MTK_PPE_ENTRIES`.
- `mtk_ppe_debugfs_init()` creates `/sys/kernel/debug/ppeN/entries` and `/sys/kernel/debug/ppeN/bind`.

## Control Flow

When a debugfs file is read, the generated show function calls `mtk_ppe_debugfs_foe_show()`. The function scans the full FOE table using `mtk_foe_get_entry()`, skips invalid entries, optionally filters to `MTK_FOE_STATE_BIND`, reads MIB accounting via `mtk_foe_entry_get_mib()`, decodes the packet type, fills endpoint pointers for IPv4/IPv6 formats, reconstructs MAC addresses from `struct mtk_foe_mac_info`, and emits one line per entry.

## Dependencies

The file depends on debugfs, seq_file through `DEFINE_SHOW_ATTRIBUTE`, IPv6 address helpers, and the MediaTek Ethernet/PPE definitions from `mtk_eth_soc.h`. It relies on the FOE memory and optional accounting table initialized by `mtk_ppe_init()`.

## Integration Points

- `mtk_ppe_init()` calls `mtk_ppe_debugfs_init()` once a PPE instance has allocated its tables.
- `mtk_ppe.c` owns `mtk_foe_entry_get_mib()` and table entry lookup.
- User-space diagnostics consume the debugfs files to inspect offloaded flows.

## Risks

- The type switch mostly assumes route/NAT entry layouts; bridge entries are not listed in `mtk_foe_pkt_type_str()` and L2 field selection falls back to IPv4 for types below DS-LITE.
- Debugfs reads race with hardware and software flow updates; there is no PPE lock around the full table scan, so output is diagnostic rather than transactional.
- Reading accounting may clear or roll up hardware counters depending on PPE MIB configuration, affecting subsequent stat deltas.
- Pointer casts reconstruct MAC addresses from integer fields and assume the FOE endian conventions used by `mtk_foe_entry_prepare()`.

## Test/Build Signals

- `mtk_ppe_debugfs.o` is unconditionally part of `mtk_eth-y` for `CONFIG_NET_MEDIATEK_SOC`; debugfs helper behavior still depends on kernel debugfs support.
- Runtime checks are simple: debugfs should contain `ppe0/entries` and `ppe0/bind` after PPE initialization, and reads should not fault while flows are added/removed.
- Useful validation traffic includes IPv4 NAT, IPv6 route, VLAN, and WDMA/WED offloaded flows to verify formatting and counters.
