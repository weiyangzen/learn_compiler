# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_ppe_offload.c

## Purpose

`mtk_ppe_offload.c` translates Linux tc flower flow offload requests into MediaTek PPE FOE entries. It validates supported matches/actions, builds FOE data for L2 bridge, IPv4 HNAPT, and IPv6 5-tuple flows, handles output device selection including DSA and WED/WDMA, and implements tc replace/destroy/stats commands.

## Important APIs/Data Structures

- `struct mtk_flow_data` is a temporary parse/build object holding Ethernet addresses, IPv4/IPv6 addresses, ports, ingress VLAN, VLAN push stack, and PPPoE push state.
- `mtk_flow_ht_params` indexes `struct mtk_flow_entry` objects by tc cookie in `eth->flow_table`.
- Public APIs are `mtk_flow_offload_cmd()`, `mtk_eth_setup_tc()`, and `mtk_eth_offload_init()`.
- Helper paths include address setters, mangle handlers for Ethernet/IPv4/ports, WDMA forward-path discovery, DSA port discovery, output device/PSE queue selection, and ingress device validation.

## Control Flow

`mtk_eth_setup_tc()` handles `TC_SETUP_BLOCK` and `TC_SETUP_FT` by registering an ingress clsact flower callback. The callback calls `mtk_flow_offload_cmd()`, which serializes commands with `mtk_flow_offload_mutex`.

For `FLOW_CLS_REPLACE`, the code rejects duplicate cookies, validates meta/control/basic keys, selects offload type from address type, reads Ethernet/VLAN/IPv4/IPv6/port keys, processes actions, applies mangle actions, prepares a FOE entry, applies VLAN/PPPoE transforms, resolves the redirect output to WDMA/WED, DSA, or GMAC, and commits the resulting `mtk_flow_entry` into the selected PPE. If a WED path is used, it increments WED offload state through `mtk_wed_flow_add()`.

For destroy, it looks up the cookie, clears the PPE entry, removes the rhashtable node, decrements WED flow state when needed, and frees the entry. For stats, it refreshes PPE idle time, sets `lastused`, and adds MIB deltas when a hardware hash is bound.

## Dependencies

The file depends on the tc flower/flow offload API, rhashtable, IPv4/IPv6 headers, DSA helpers, `mtk_eth_soc.h`, and `mtk_wed.h`. It uses WED only when `CONFIG_NET_MEDIATEK_SOC_WED` and forward-path metadata identify a `DEV_PATH_MTK_WDMA` path.

## Integration Points

- `mtk_ppe.c` provides FOE prepare/set/commit/clear/idle/accounting APIs.
- `mtk_wed.c` calls `mtk_flow_offload_cmd()` from its WED-specific tc block callback, and this file calls `mtk_wed_flow_add()`/`mtk_wed_flow_remove()` for WDMA paths.
- DSA integration recognizes `DSA_TAG_PROTO_MTK` and rewrites output to the conduit device while setting DSA metadata in the FOE entry.
- The main Ethernet driver calls `mtk_eth_offload_init()` to initialize `eth->flow_table`.

## Risks

- Unsupported match/action combinations return `-EOPNOTSUPP`; adding new tc features requires careful hardware capability checks.
- The two-pass mangle handling updates Ethernet fields first and L3/L4 fields later; ordering mistakes can produce inconsistent FOE entries.
- Error paths must balance WED flow references; the replace path removes WED state when allocation/commit/insert fails after WED enable.
- Ingress device selection for NETSYS v2+ can override `ppe_index` from `mac->ppe_idx`; incorrect device validation routes flows to the wrong PPE.
- Stats rely on `entry->hash` becoming bound asynchronously by packet checks, so newly installed flows may have no MIB data yet.

## Test/Build Signals

- Built into `mtk_eth.o` under `CONFIG_NET_MEDIATEK_SOC`.
- `CONFIG_NET_MEDIATEK_SOC_WED` changes WDMA forward-path behavior via `mtk_wed.h` stubs or real functions.
- Test signals include successful `tc filter add ... flower ... action mirred egress redirect` offload, proper `skip_sw` acceptance/rejection, flow stats increasing, and clean destroy.
- Coverage should include bridge flows, IPv4 NAT with port/IP mangle, IPv6 5-tuple redirect, VLAN push/pop constraints, PPPoE push, DSA output, WED output, duplicate-cookie rejection, and unsupported action rejection.
