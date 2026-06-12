# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/item.h

## Purpose
`item.h` is the register/command field-access generator for `mlxsw`. It defines a compact `struct mlxsw_item` descriptor and macros that generate typed inline getters, setters, buffer copy helpers, and bit-array accessors for packed big-endian hardware layouts.

## Important APIs/Data Structures
- `struct mlxsw_item` describes field offset, indexed step, in-step offset, shift, element size, bit/byte size, name, and no-real-shift behavior.
- Low-level helpers include `__mlxsw_item_get8/16/32/64()`, matching setters, buffer copy helpers, and bit-array helpers.
- Public macro families include `MLXSW_ITEM8/16/32/64`, indexed variants, `MLXSW_ITEM_BUF`, `MLXSW_ITEM_BUF_INDEXED`, `MLXSW_ITEM_BIT_ARRAY`, and `MLXSW_ITEM32_LP` for split local-port fields.

## Control Flow
Macro expansion creates one static `mlxsw_item` descriptor and inline accessor functions per field. Runtime helpers validate alignment with `BUG_ON()`/`BUG()` for descriptor mistakes, perform endian conversion for multi-byte fields, mask/shift values, and compute indexed offsets. Bit-array helpers reverse logical indexes for big-endian bit array representation and clamp out-of-range indexes after a warning.

## Dependencies
The header depends on Linux types, string helpers, bit operations, endian helpers, and logging/BUG macros provided by kernel includes. It is included by hardware-layout headers such as `pci_hw.h` and by register/command definitions elsewhere in `mlxsw`.

## Integration Points
Generated helpers are used throughout the driver to avoid open-coded bit manipulation for hardware command mailboxes, register payloads, WQEs, CQEs, and EQEs. Because names encode `_type`, `_cname`, and `_iname`, generated functions form a stable internal API like `mlxsw_pci_cqe_trap_id_get()`.

## Risks
Descriptor errors are fatal: bad alignment or missing indexed step can trigger `BUG()`. All multi-byte accesses assume the buffer is suitably aligned for casts to `__be16`, `__be32`, or `__be64`. Field sizes passed to `GENMASK()` must be valid for the selected integer width. Since macros emit static objects in headers, definitions must remain in one translation unit per generated field name.

## Test/Build Signals
Build failures will reveal duplicate generated names or invalid macro use. Runtime validation is mostly indirect: register command paths should decode expected values, and no `mlxsw: item bug` logs or BUGs should occur under normal hardware access.
