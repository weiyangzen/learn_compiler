# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr_ste_v1.h

## Purpose
`mlx5_ifc_dr_ste_v1.h` defines the v1-specific hardware bitfield schemas for software steering entries and v1 action encodings. It is the layout companion to `dr_ste_v1.c`.

## Important APIs and Data Structures
- `enum mlx5_ifc_ste_v1_modify_hdr_offset` defines the v1 modify-header QW offset.
- Single-action layouts cover flow tag, modify list, remove header to header, and remove by size.
- Double-action layouts cover copy, set, add, insert inline, insert by pointer, and accelerated modify action list.
- Match/control layouts include `ste_match_bwc_v1`, `ste_mask_and_match_v1`, and `ste_match_ranges_v1`.
- Packet match layouts include v1 L2 source/destination variants, IPv4 5-tuple, tunnel L2, IPv4 misc, L4, L4 misc, MPLS, GRE, source GVMI/QP, and ICMP.

## Control Flow
There is no executable control flow. The runtime control is in `dr_ste_v1.c`, which uses these struct names with `MLX5_SET`, `MLX5_GET`, and `MLX5_ADDR_OF` to encode fields into raw STE/action memory.

## Dependencies
The header is standalone but assumes inclusion in code that has the mlx5 interface macro infrastructure available. It is included directly by `dr_ste_v1.c`. It complements `mlx5_ifc_dr.h`, which contains common and newer-format layouts.

## Integration Points
Every v1 STE builder and action setter depends on these schema names. v2 also indirectly depends on them because v2 reuses most v1 builders and action setters. v3 still uses some v1 constants and generic action IDs, but overrides selected bitfield layouts with v3 structures from `mlx5_ifc_dr.h`.

## Risks
The file is a hardware layout definition. Bit widths and field order must remain exact. Because the C structs are arrays of bit lengths rather than natural C members, they are intended for macro-driven packing only. If a field is renamed or moved, compile errors may identify direct users, but if a width is wrong the build can pass and hardware behavior can fail. The shared use by v2 makes v1 layout changes risky beyond v1 hardware.

## Test and Build Signals
Build signal is successful compilation of v1 and v2 STE implementations. Runtime tests should cover v1 packet matches and all v1 action encodings: flow tag, modify list, accelerated modify list, set/add/copy, insert pointer/inline, remove header, remove by size, ASO, counters, and match ranges. Packet-level hardware tests are required to validate bitfield placement.
