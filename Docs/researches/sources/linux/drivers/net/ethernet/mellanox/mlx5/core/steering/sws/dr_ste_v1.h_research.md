# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.h

## Purpose
`dr_ste_v1.h` is the public internal contract for the v1 software-steering entry encoder. It defines the v1 lookup-type namespace, action IDs, action sizes, header anchors, modify-field identifiers, and function prototypes used by v1 itself and by v2/v3 context implementations.

## Important APIs and Data Structures
- `DR_STE_CALC_DFNR_TYPE(lookup_type, inner)` maps an outer/inner match kind to its v1 lookup type.
- `enum dr_ste_v1_entry_format` defines BWC byte, BWC dword, match, and match-range STE formats.
- The anonymous lookup-type enum defines values such as `DR_STE_V1_LU_TYPE_ETHL2_*`, IPv4/IPv6, MPLS, GRE, flex parser, registers, source QP/GVMI, and `DONT_CARE`.
- `enum dr_ste_v1_header_anchors` names hardware anchors used by insert/remove/decap actions.
- `enum dr_ste_v1_action_size` fixes single, double, and triple action slot sizes.
- `enum dr_ste_v1_action_id` defines hardware action IDs for copy, set, add, remove, insert, flow tag, accelerated modify list, modify list, ASO, counter, and special L3 encap.
- The modify-field enum maps software modify-header fields to v1 hardware field numbers.
- Prototypes cover STE initialization, address setters/getters, RX/TX action packing, individual action encoders, decap-L3 action list construction, modify-header pattern/argument allocation, and all v1 match-builder initializers.

## Control Flow
This header has no runtime control flow, but it shapes runtime dispatch. Common steering code obtains a `mlx5dr_ste_ctx`, then calls builder-init callbacks declared here to populate `struct mlx5dr_ste_build`. Action creation and rule building call the declared setters through the context table. Later hardware versions include this header to reuse v1 builders while substituting selected data tables or action encoders.

## Dependencies
The header includes `dr_types.h` and `dr_ste.h`. That brings in the direct-rule object graph, match parameter structures, action attributes, steering context type, and common STE constants/macros. It also relies on mlx5 firmware field enums such as `MLX5_ACTION_IN_FIELD_*`, which are used by the implementation's modify-field arrays.

## Integration Points
`dr_ste_v2.c` and `dr_ste_v3.c` depend on these declarations to build their context tables. `dr_ste_v1.c` provides the implementations. The rest of the software-steering subsystem interacts through `struct mlx5dr_ste_ctx` rather than calling most functions directly, but the prototypes define which v1 building blocks can be reused across formats.

## Risks
The numeric constants are hardware ABI. Renumbering lookup types, action IDs, anchors, action sizes, or modify fields would corrupt generated STEs. The header exposes many v1 functions that mutate match parameters while building tags; new callers must preserve that convention. Since v2/v3 reuse this header, a seemingly v1-only prototype or semantic change can affect newer formats.

## Test and Build Signals
Build signal is successful compilation of `dr_ste_v1.c`, `dr_ste_v2.c`, `dr_ste_v3.c`, and common steering files with `CONFIG_MLX5_SW_STEERING`. Runtime signal is that rules using each declared builder/action encode successfully on devices using v1-compatible or derived contexts. Compile failures in v2/v3 are especially useful indicators that this contract changed incompatibly.
