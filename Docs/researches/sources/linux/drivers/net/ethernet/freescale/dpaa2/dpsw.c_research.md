# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpsw.c

## Purpose
This file implements the DPAA2 Data Path Switch API as Management Complex command wrappers. It does not implement switching policy locally; it marshals caller data into packed DPSW command payloads, sends them to firmware, and decodes returned attributes or IDs.

## Important APIs/data structures
The exported API covers object lifecycle (`dpsw_open()`, `dpsw_close()`, `dpsw_enable()`, `dpsw_disable()`, `dpsw_reset()`), IRQ control, switch and interface attributes, link configuration/state, TCI/STP/counters, interface enable/disable, max frame length, VLAN membership, FDB tables and entries, control interface queues/pools, API version, port MAC address reads, egress flood, per-interface learning mode, ACL table/rule programming, and reflection/mirroring.

`build_if_id_bitmap()` is the only local helper. It converts up to `DPSW_MAX_IF` interface IDs into a little-endian 64-bit bitmap, ignoring IDs outside the valid range. ACL preparation uses `dpsw_acl_prepare_entry_cfg()` to serialize `struct dpsw_acl_key` into a DMA-visible external buffer.

## Control flow
Most functions follow the same pattern: initialize `struct fsl_mc_command`, encode the command header with `mc_encode_cmd_header()`, cast `cmd.params` to a command structure from `dpsw-cmd.h`, fill fields with endian conversion and bitfield helpers, call `mc_send_command()`, then optionally decode response fields.

Lifecycle calls produce or consume an MC token. Attribute calls decode response payloads into `struct dpsw_attr`, `struct dpsw_if_attr`, or `struct dpsw_ctrl_if_attr`. VLAN, multicast, ACL interface, and flood commands call `build_if_id_bitmap()`. FDB unicast/multicast and port-MAC functions reverse MAC byte order when moving between API arrays and MC payloads. ACL add/remove entry commands require the caller to first prepare and DMA-map the key buffer.

## Dependencies
The file depends on `<linux/fsl/mc.h>` for command transport and on `dpsw.h`/`dpsw-cmd.h` for the public API and packed ABI. It relies heavily on Linux endian helpers and bit helpers. It does not call netdev switching APIs directly in this file.

## Integration points
This is the low-level DPSW control layer for DPAA2 Ethernet switch users. Higher layers open a DPSW object, configure ports, VLANs, FDBs, ACLs, control queues, learning, flooding, and reflection through these wrappers, then close the object token. `dpsw_get_api_version()` can be used before feature-dependent operations.

## Risks
Input validation is minimal. Invalid interface IDs are silently ignored by bitmap construction if they are greater than or equal to `DPSW_MAX_IF`, while `num_ifs` beyond `DPSW_MAX_IF` is truncated. Many commands rely on firmware for semantic validation. Endian conversion and packed bitfield use are critical. ACL key buffers must be zeroed, prepared, DMA-visible, and kept alive by callers, otherwise firmware may read invalid rule data. MAC byte reversal is a repeated subtle dependency.

## Test/build signals
Compile coverage should catch missing command structures and prototypes. Runtime validation needs MC-backed tests that open a DPSW object, query attributes, toggle link/interface state, add/remove VLAN and FDB entries, set control interface queues/pools, and program ACL entries. Error-path coverage should include MC command failures and boundary values for interface lists and FDB dumps.
