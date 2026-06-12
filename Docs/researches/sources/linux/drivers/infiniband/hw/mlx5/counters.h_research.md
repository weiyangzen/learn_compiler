# Research: sources/linux/drivers/infiniband/hw/mlx5/counters.h

## Purpose
`counters.h` declares the internal mlx5 RDMA counter API shared between `counters.c` and other mlx5 provider files. It exposes lifecycle, flow-counter, counter-ID, and operation-flow-counter sharing helpers.

## Important APIs/Data Structures
- `mlx5_ib_counters_init()` and `mlx5_ib_counters_cleanup()` install/remove counter support for a `struct mlx5_ib_dev`.
- `mlx5_ib_counters_clear_description()` clears stored userspace flow-counter descriptions when safe.
- `mlx5_ib_flow_counters_set_data()` associates an `ib_counters` object with mlx5 flow-counter data from a flow create command.
- `mlx5_ib_get_counters_id()` returns a firmware Q-counter set ID for a zero-based port number.
- `mlx5r_is_opfc_shared_and_in_use()` lets flow-steering code reuse packet/byte operation flow counters.
- The header includes `mlx5_ib.h`, which supplies `struct mlx5_ib_dev`, `struct mlx5_ib_create_flow`, and `struct mlx5_ib_op_fc`.

## Control Flow
There is no runtime control flow in the header. It provides compile-time declarations and an include guard for the counter subsystem interface.

## Dependencies
The header depends on mlx5 RDMA private types and RDMA core counter types that are reachable through `mlx5_ib.h`. It must stay synchronized with the function definitions in `counters.c` and with flow/QP/initialization callers.

## Integration Points
Initialization code calls the lifecycle functions. Flow creation code calls `mlx5_ib_flow_counters_set_data()`. QP or resource paths can ask for counter IDs through `mlx5_ib_get_counters_id()`. Flow-steering helpers can call the operation-flow-counter sharing predicate to avoid duplicate packet/byte flow counters.

## Risks
Because this header exposes private mlx5 counter details, changes in `mlx5_ib.h` or `counters.c` can break all including files. The `port_num` convention for `mlx5_ib_get_counters_id()` is zero-based in the declaration comments from the implementation, so callers must not pass RDMA core one-based port numbers without adjustment.

## Test/Build Signals
Compilation of mlx5 provider objects is the main signal. Type mismatches, missing prototypes, or unresolved symbols in flow, QP, and initialization code indicate drift between this header and `counters.c`.
