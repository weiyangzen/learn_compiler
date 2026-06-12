# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_ppe_regs.h

## Purpose

`mtk_ppe_regs.h` defines PPE register offsets, bit masks, field masks, and small enums used to configure MediaTek PPE global state, flow parsing, table behavior, aging, binding, MTU checks, cache control, and MIB accounting.

## Important APIs/Data Structures

- Global/flow registers include `MTK_PPE_GLO_CFG`, `MTK_PPE_FLOW_CFG`, and `MTK_PPE_IP_PROTO_CHK`.
- Table configuration uses `MTK_PPE_TB_CFG`, `MTK_PPE_TB_BASE`, `MTK_PPE_TB_USED`, bind-rate/limit/age registers, and search miss/scan/keepalive enums.
- MTU configuration uses `MTK_PPE_VLAN_MTU0` and `MTK_PPE_VLAN_MTU1` field masks for no tag through three tags.
- Cache control uses `MTK_PPE_CACHE_CTL` and MIB cache/configuration uses `MTK_PPE_MIB_CFG`, `MTK_PPE_MIB_TB_BASE`, serial read registers, and counter field masks.
- `MTK_PPE_SBW_CTRL` and default CPU port registers support newer NETSYS setup.

## Control Flow

This header does not execute code. `mtk_ppe_start()` writes most of these registers during PPE bring-up, `mtk_ppe_stop()` clears aging and global enable state, `mtk_ppe_prepare_reset()` manipulates keepalive/scan settings before reset, `mtk_ppe_update_mtu()` writes VLAN MTU registers, cache helpers write `MTK_PPE_CACHE_CTL`, and MIB helpers poll/read the serial MIB registers.

## Dependencies

It depends on kernel `BIT()`, `GENMASK()`, and `FIELD_PREP()`/`FIELD_GET()` usage from including C files. The header is consumed together with `mtk_ppe.h` and `mtk_eth_soc.h`.

## Integration Points

- `mtk_ppe.c` is the direct consumer for all register programming and polling.
- PPE debug/accounting behavior in `mtk_ppe_debugfs.c` indirectly depends on MIB register layout through `mtk_foe_entry_get_mib()`.
- SoC version checks in `mtk_ppe.c` select which register fields are written for NETSYS v1/v2/v3.

## Risks

- `MTK_PPE_GLO_CFG_MCAST_ENTRIES` is spelled with `GNEMASK`, which would fail compilation if the macro is referenced; it is not used in the listed PPE code.
- Duplicate `MTK_PPE_KEEPALIVE` definitions must remain identical to avoid confusion.
- Incorrect field masks can misprogram table size, aging, cache, or MIB behavior and are difficult to detect without hardware.
- Register offsets are hardware ABI; changing them requires datasheet validation.

## Test/Build Signals

- Compile coverage comes through `mtk_ppe.c` under `CONFIG_NET_MEDIATEK_SOC`.
- A strong compile signal would be adding `W=1` or allmodconfig-style builds to catch unused broken macros if referenced later.
- Runtime signals include PPE start without busy timeouts, offload flows binding, MTU limit behavior matching device MTU/VLAN tags, and MIB counters incrementing.
