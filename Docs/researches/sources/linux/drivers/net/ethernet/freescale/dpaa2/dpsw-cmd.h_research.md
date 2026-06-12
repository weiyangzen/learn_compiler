# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpsw-cmd.h

## Purpose
This header defines the binary Management Complex command ABI for DPAA2 Data Path Switch (DPSW) objects. It maps the high-level switch API in `dpsw.h` and `dpsw.c` onto command IDs, command versions, bitfield packing helpers, and packed request/response structures.

## Important APIs/data structures
The command namespace starts with `DPSW_VER_MAJOR`, `DPSW_VER_MINOR`, `DPSW_CMD_ID()`, and `DPSW_CMD_V2()`. `DPSW_CMDID_*` values cover object lifecycle, IRQs, attributes, interface state, VLAN membership, FDB management, control interface queues and pools, API version, egress flood configuration, learning mode, ACLs, and reflection.

Bitfield helpers `DPSW_MASK()`, `dpsw_set_field()`, `dpsw_get_field()`, and `dpsw_get_bit()` encode sub-byte fields inside packed command bytes. The packed structures mirror every MC operation, including `dpsw_rsp_get_attr`, `dpsw_rsp_if_get_attr`, `dpsw_cmd_vlan_add_if`, `dpsw_cmd_fdb_unicast_op`, `dpsw_cmd_fdb_multicast_op`, `dpsw_cmd_ctrl_if_set_pools`, `dpsw_cmd_acl_entry`, and `dpsw_prep_acl_entry`.

## Control flow
There is no executable flow in this file. Runtime code chooses a command ID, casts `cmd.params` to the matching packed structure, fills little-endian fields and bitfields, sends the command, and decodes response structures from the same buffer. Interface-set commands often use a 64-bit interface bitmap. ACL entries use a separate DMA buffer whose layout is `struct dpsw_prep_acl_entry`.

## Dependencies
The file includes `dpsw.h` for API-level constants such as `DPSW_MAX_IF` and `DPSW_MAX_DPBP`. It also depends on kernel bit helpers such as `GENMASK()` and `BIT()` being available through surrounding includes. All multi-byte command fields use `__le16`, `__le32`, or `__le64`.

## Integration points
`dpsw.c` is the direct consumer and performs the endian conversion and command dispatch. `dpsw.h` publishes the caller-facing configuration structures that are translated into these packed command layouts.

## Risks
The highest risk is MC ABI mismatch. Packed layout, field order, command version, and bit positions must match firmware exactly. Some commands use version 2 while similar commands use base version, so changing macros globally could break compatibility. MAC addresses are stored in reversed byte order by `dpsw.c`, which is easy to mishandle if new FDB command helpers are added.

## Test/build signals
Build signals are compile coverage of every packed structure referenced by `dpsw.c`. Runtime signals require MC command success for switch setup, VLAN/FDB operations, ACL programming, and control interface configuration. There are no standalone tests in the header.
