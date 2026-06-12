# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_ppe.c

## Purpose

`mtk_ppe.c` implements MediaTek Packet Processing Engine management. It allocates and initializes the FOE hardware table, prepares and mutates FOE entries, commits software flow entries to hardware, handles L2 subflow binding from packets, manages MIB accounting, and starts/stops/resets the PPE engine.

## Important APIs/Data Structures

- Public APIs include `mtk_ppe_init()`, `mtk_ppe_deinit()`, `mtk_ppe_start()`, `mtk_ppe_stop()`, `mtk_ppe_prepare_reset()`, `mtk_ppe_update_mtu()`, `mtk_foe_entry_prepare()`, setters for IPv4/IPv6/VLAN/PPPoE/DSA/WDMA/queue/PSE port, `mtk_foe_entry_commit()`, `mtk_foe_entry_clear()`, `mtk_foe_entry_idle_time()`, `__mtk_ppe_check_skb()`, and `mtk_foe_entry_get_mib()`.
- `struct mtk_ppe` owns MMIO base, FOE table DMA memory, optional MIB table and software accounting table, flow bucket heads, L2 rhashtable, and timestamp throttling state.
- `struct mtk_flow_entry` from `mtk_ppe.h` represents tc/PPE software state and can be L4, L2 bridge, or an L2 subflow.
- `mtk_flow_l2_ht_params` hashes `struct mtk_foe_bridge` keys for bridge/L2 offload lookup.
- A file-static `ppe_lock` serializes FOE table and software flow mutations.

## Control Flow

Initialization allocates `struct mtk_ppe`, initializes the L2 rhashtable, allocates coherent FOE memory, allocates flow buckets, optionally allocates MIB/accounting memory, and registers debugfs. `mtk_ppe_start()` clears and programs the FOE table, writes table base/configuration, enables cache, sets flow parsing/aging/bind limits, enables the engine, and enables MIB accounting when supported.

tc offload code prepares a `struct mtk_foe_entry` with `mtk_foe_entry_prepare()` and setter helpers, then calls `mtk_foe_entry_commit()`. Non-bridge flows are bucketed by `mtk_ppe_hash_entry()` and are not written to hardware until a matching unbound packet is checked. Bridge flows are inserted in the L2 rhashtable. `__mtk_ppe_check_skb()` examines the hardware entry for an RX hash, commits matching L4 flows, or uses packet L2/VLAN/DSA information to locate an L2 bridge rule and create a hardware subflow.

Clearing a flow removes it from hash lists/rhashtables, invalidates any hardware FOE entry, clears the PPE cache, resets accounting, and frees dynamically allocated L2 subflows. Idle/stat queries refresh software state from hardware and decode timestamp deltas. Stop invalidates all entries, disables cache/aging/offload, and waits for the hardware busy bit to clear.

## Dependencies

The file depends on `mtk_eth_soc.h`, `mtk_ppe.h`, and `mtk_ppe_regs.h` for state, FOE layout, and register definitions. It uses kernel DMA APIs, MMIO accessors, `readl_poll_timeout()`, rhashtable, hlist, spinlocks, DSA helpers, VLAN helpers, IPv6 address conversion, and skb metadata.

## Integration Points

- `mtk_ppe_offload.c` calls the FOE prepare/set/commit/clear/stat APIs for tc flower offload.
- `mtk_ppe_debugfs.c` reads FOE entries and MIB accounting through `mtk_foe_get_entry()` and `mtk_foe_entry_get_mib()`.
- `mtk_wed.c` calls `mtk_ppe_check_skb()` through WED packet checking for unbound-rate-reached packets.
- Main Ethernet probe/start/stop/reset code owns the lifecycle of `eth->ppe[]` and invokes PPE start/stop/update/reset hooks.

## Risks

- FOE entry layout differs across NETSYS versions; writes to `ib1`, `ib2`, WDMA info, timestamp, and MIB bits must use the correct masks.
- Hardware visibility relies on `wmb()`/`dma_wmb()` ordering before publishing `ib1`; removing barriers can expose partial entries to PPE.
- L2 subflows are allocated with `GFP_ATOMIC` while holding `ppe_lock`; allocation failure silently leaves hardware acceleration absent.
- Accounting pointer arithmetic uses `void *acct_table + index * size`, so compiler assumptions and table sizing must remain valid.
- Reset/start sequences depend on polling hardware busy bits; timeouts indicate hardware or sequencing failures.

## Test/Build Signals

- Built into `mtk_eth.o` under `CONFIG_NET_MEDIATEK_SOC`.
- Compile checks should cover SoCs with `has_accounting`, NETSYS v1, v2, and v3 `foe_entry_size` values.
- Runtime validation includes PPE debugfs entries showing valid bound flows, tc offload flows receiving stats, and no `"PPE table busy"` or `"MIB table busy"` errors.
- Traffic tests should cover IPv4 HNAPT, IPv6 3/5 tuple, bridge/L2 subflows, VLAN/PPPoE tags, DSA output, WDMA/WED output, MTU changes, and reset/stop/start cycles.
