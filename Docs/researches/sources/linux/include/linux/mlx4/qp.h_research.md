# Research: sources/linux/include/linux/mlx4/qp.h

## Purpose
This header defines mlx4 queue-pair state, context, work-queue element layouts, RSS context, QP update attributes, and QP transition/query helper APIs.

## Important APIs/Data Structures
Enums cover QP optional parameters, states, service types, path migration, permission bits, RSS flags, path/control/VLAN bits, update masks, WQE control flags, bind/FMR permissions, and supported QP update attributes. Structures include `mlx4_rss_context`, `mlx4_qp_path`, `mlx4_qp_context`, `mlx4_update_qp_context`, WQE segment layouts, and `mlx4_update_qp_params`. APIs include lookup, update, modify, query, transition-to-ready, remove, entropy calculation, and put.

## Control Flow
Callers allocate a QP through device APIs, build a QP context, transition it through reset/init/RTR/RTS states with `mlx4_qp_modify()` or `mlx4_qp_to_ready()`, post WQEs matching the segment layouts, and handle updates/query/removal later.

## Dependencies
It includes types, Ethernet constants, and mlx4 device definitions. QP lookup uses the device radix tree and masks QPNs by the device QP capacity.

## Integration Points
The header is shared by mlx4 RDMA and Ethernet queue setup, RSS indirection QPs, RoCE entropy, VLAN/source-check policy, memory-registration WQEs, and firmware QP commands.

## Risks
QP context and WQE structures mirror firmware layout and use big-endian fields. State transitions must match firmware rules. Some WQE flag bits overlap by opcode context, so callers must set them only in valid segment types.

## Test/Build Signals
Runtime signals include successful QP state transitions, traffic through posted WQEs, RSS distribution, VLAN/source-check updates, QP query consistency, and proper refcount completion on `mlx4_put_qp()`.
