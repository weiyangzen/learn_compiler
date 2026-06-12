# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.c

## Purpose

This file implements STMMAC VLAN hardware operations for filtering, hash/perfect matching, RX tag extraction, RX strip mode, TX insertion mode selection, and VLAN filter capacity discovery.

## Important APIs/data structures

The exported operation tables are `dwmac_vlan_ops`, `dwxlgmac2_vlan_ops`, and `dwxgmac210_vlan_ops`. They fill `struct stmmac_vlan_ops` with callbacks for VLAN hash updates, VLAN insertion, RX filter add/delete/restore, RX tag extraction, and hardware VLAN mode.

Runtime state is stored in `struct mac_device_info`: `pcsr`, `num_vlan`, `vlan_filter[]`, `hw_vlan_en`, and descriptor callbacks.

## Control flow

Single-filter hardware writes the VID directly through `vlan_write_single()`. Extended filter hardware writes `VLAN_TAG_DATA`, selects an index through `VLAN_TAG`, starts an operation with `VLAN_TAG_CTRL_OB`, and polls until the operation completes.

Add/delete RX filter paths validate VID range, handle single-filter limitations, find duplicate or free extended-filter slots, program hardware when the netdev is running, and update the software shadow table. Restore writes every shadowed filter back to hardware. Hash/perfect update paths program `VLAN_HASH_TABLE` and `VLAN_TAG`; XGMAC variants also toggle `XGMAC_FILTER_VTFE`.

RX acceleration checks descriptor VLAN-valid state and attaches `ETH_P_8021Q` tags with `__vlan_hwaccel_put_tag()`. Hardware mode selects strip-all or strip-none and enables descriptor reporting.

## Dependencies

The file depends on `stmmac.h`, `stmmac_vlan.h`, register I/O, `readl_poll_timeout()`, netdev VLAN APIs, descriptor callbacks, and XGMAC packet-filter definitions from the included header chain.

## Integration points

The STMMAC core uses the selected `stmmac_vlan_ops` from MAC hardware descriptors. Netdev VLAN add/kill/restore paths call add/delete/restore operations, RX processing calls `rx_hw_vlan`, and transmit setup can call `enable_vlan` for insertion behavior.

## Risks

Single-filter mode cannot represent VID 0 as a normal filter because VID 0 means VLAN promiscuous, so add returns `-EPERM`. Extended filters can fill up and return `-EPERM`. Hardware access timeout returns `-EBUSY`. Double-VLAN flags must be set consistently across hash/perfect paths or filtering semantics will be wrong.

## Test/build signals

Build requires VLAN ops declarations and XGMAC definitions. Runtime signals include successful VLAN add/delete, no `MAC_VLAN_Tag_Filter` timeouts, correct VLAN selftest results, correct descriptor tag delivery, and capacity from `stmmac_get_num_vlan()` matching hardware feature bits.
