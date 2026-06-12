# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/police.c

## Purpose
Implements TC police action parsing for mlx5e rate and MTU metering offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_police`. Helpers validate police control actions, convert kernel police parameters into `mlx5e_flow_meter_params`, create or reuse flow meter handles, and prepare branching attributes for conform/exceed paths.

## Control Flow
Validation checks supported control actions and rejects unsupported combinations. Parsing builds meter attributes, attaches a meter handle, creates post-meter state for branch actions, and adjusts flow attributes so packets pass through meter/post-meter steering. Post-parse finalizes branch behavior where needed.

## Dependencies
Includes `act.h`, `en/tc_priv.h`, and `fs_core.h`. It depends on `meter.c`, `post_meter.c`, flow counter support, police action fields, and branch-control state from `act.h`.

## Integration Points
Connects TC police actions with mlx5 ASO flow meters and post-meter green/red steering tables. Registered in FDB and NIC action tables where meter support is available.

## Risks
Police offload has many unsupported software semantics; control-action validation must remain strict. Meter handles are refcounted shared resources, so parse failure cleanup is important. Incorrect branch setup can invert conform/exceed behavior or leak counters.

## Test/Build Signals
Build requires meter and flow steering symbols. Runtime signals include TC police offload with byte/packet rate modes, MTU policing, stats reporting, and extack rejection for unsupported controls.
