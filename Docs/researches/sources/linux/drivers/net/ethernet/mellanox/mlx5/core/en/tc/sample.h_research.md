# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.h

## Purpose
Declares mlx5e TC sample offload data and APIs.

## Important APIs and Data Structures
Defines `struct mlx5e_sample_attr` with psample group, rate, truncation size, restore object ID, sampler ID, and backpointer to sample flow state. Declares sample skb delivery, offload/unoffload, init, and cleanup APIs, with stubs when sample support is disabled.

## Control Flow
Callers initialize sample private state for an eswitch, parse sample attributes into `mlx5_flow_attr`, offload the sample flow, unoffload it on deletion, and cleanup global sample state at teardown.

## Dependencies
Includes `eswitch.h` and references flow attr, psample private state, and post-action types.

## Integration Points
Included by action parsing and sample offload implementation. The sample attribute embedded in `mlx5_flow_attr` connects parse-time TC sample parameters to offload-time hardware sampler state.

## Risks
Disabled stubs return `-EOPNOTSUPP` or no-op, so callers must handle unavailable sample support. The `sample_flow` backpointer is owned by offload code and must not be used after unoffload.

## Test/Build Signals
Compile-time coverage includes enabled and disabled sample configurations. Runtime signals include sample offload lifecycle and psample packet emission.
