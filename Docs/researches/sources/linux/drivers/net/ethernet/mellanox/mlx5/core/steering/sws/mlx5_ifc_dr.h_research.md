# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr.h

## Purpose
`mlx5_ifc_dr.h` defines the hardware bitfield layouts used by mlx5 direct-rule software steering for general STE formats, match tags, action encodings, ASO, and v3 packet edit actions. These structs are consumed by `MLX5_SET`, `MLX5_GET`, and `MLX5_ADDR_OF` macros to pack and unpack raw STE bytes.

## Important APIs and Data Structures
- `MLX5DR_STE_LU_TYPE_DONT_CARE` defines the generic don't-care lookup type.
- Generic/control STE layouts include `mlx5_ifc_ste_general_bits`, `ste_sx_transmit_bits`, `ste_rx_steering_mult_bits`, and `ste_modify_packet_bits`.
- Match layouts include L2 source/destination, IPv4 5-tuple, IPv6 source/destination, tunnel L2, IPv4 misc, L4, L4 misc, MPLS, registers, GRE, flex parser groups, tunnel header, general purpose, source GVMI/QP, ICMP-adjacent structures, and L2 header structures.
- Modify action layouts include `mlx5_ifc_dr_action_hw_set_bits` and `mlx5_ifc_dr_action_hw_copy_bits`.
- ASO layouts include flow meter and double-action ASO structures.
- v3 action layouts include remove-header, remove-by-size, insert-with-inline, and insert-with-pointer structures.

## Control Flow
This header has no control flow. It is a declarative schema for hardware byte layout. Runtime code passes a pointer to raw STE/action storage into `MLX5_SET`/`MLX5_GET`; the macro uses these bitfield definitions to locate fields.

## Dependencies
The file is standalone except for the mlx5 interface macro system used by includers. It is included through `dr_types.h` and indirectly by STE version implementations. The bitfield naming must match the macro-generated access pattern expected by mlx5 core headers.

## Integration Points
`dr_ste_v1.c`, `dr_ste_v3.c`, and common STE code use these definitions to encode matches, actions, byte masks, hit/miss addresses, counters, reparse bits, ASO actions, and tunnel/parser fields. `mlx5_ifc_dr_ste_v1.h` complements this file with v1-specific BWC and match layouts.

## Risks
These structs are hardware ABI definitions, not normal C data structures. Field widths, order, and names must match firmware documentation. A one-bit error can make many rules misprogram hardware while still compiling. The v3 action layouts live here rather than in a separate v3 header, so callers must choose the correct v1 versus v3 struct names for packet edit actions.

## Test and Build Signals
Build signal is successful compilation of all files using `MLX5_SET/GET` names from this header. Runtime tests should exercise each layout family: generic STE routing, L2/L3/L4 match tags, tunnel fields, metadata registers, flex parser fields, ASO flow meter, and v3 insert/remove actions. Hardware packet matching and action verification are the strongest validation because layout mistakes rarely show up in unit-style tests.
