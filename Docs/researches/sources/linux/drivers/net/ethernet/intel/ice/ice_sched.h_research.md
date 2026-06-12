# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sched.h

## Purpose
`ice_sched.h` declares the public scheduler interface for the ICE driver and defines shared constants and data structures for Tx scheduler topology, aggregators, and rate-limit profiles. It is the contract between scheduler implementation code and the rest of the driver.

## Important APIs/Data Structures
- Layer constants describe supported scheduler depths and offsets: `ICE_SCHED_5_LAYERS`, `ICE_SCHED_9_LAYERS`, `ICE_QGRP_LAYER_OFFSET`, `ICE_VSI_LAYER_OFFSET`, and `ICE_AGG_LAYER_OFFSET`.
- Burst and rate-limit constants define firmware encoding limits, accuracy multipliers, and known PSM clock frequencies.
- `struct ice_aqc_rl_profile_info` wraps a firmware RL profile element with list linkage, requested bandwidth, and profile reference count.
- `struct ice_sched_agg_vsi_info` tracks a VSI associated with an aggregator and stores active/replay traffic-class bitmaps.
- `struct ice_sched_agg_info` tracks an aggregator ID/type, its VSI membership list, active/replay TC bitmaps, and per-TC bandwidth replay state.
- Declared APIs cover firmware scheduler commands, topology initialization/cleanup, node lookup/add/move/free, VSI scheduler configuration, aggregator configuration, queue/VSI bandwidth limits, burst size configuration, suspend/resume, and replay.

## Control Flow
- Consumers first query scheduler resources and initialize a port, then use VSI configuration calls to add or update scheduler topology.
- Queue and VSI operations request parent nodes or bandwidth changes through the declared scheduler APIs.
- Aggregator operations use `ice_cfg_agg` to create/remove aggregator nodes and `ice_move_vsi_to_agg` to associate VSIs.
- Reset paths call replay declarations to restore aggregator membership and queue bandwidth after the topology is recreated.

## Dependencies
- Includes `ice_common.h`, which supplies core ICE hardware, firmware command, scheduler node, VSI context, and common helper declarations.
- Exposes types from Linux kernel lists, bitmaps, and ICE-specific enums such as `enum ice_agg_type` and `enum ice_rl_type`.
- The header relies on data types and constants defined elsewhere in the ICE driver, including `struct ice_hw`, `struct ice_port_info`, `struct ice_sched_node`, `struct ice_q_ctx`, and traffic-class limits.

## Integration Points
- Included by `ice_sched.c` and by other ICE driver modules that need scheduler configuration or replay.
- Public prototypes are used by VSI creation, queue setup, bandwidth control, SR-IOV rate limiting, reset recovery, and aggregator/devlink code.
- The struct definitions provide shared storage for aggregator state on `ice_hw` and RL profile lists on `ice_port_info`.

## Risks
- Layer offset constants encode assumptions about five-, seven-, and nine-layer scheduler layouts; firmware topology changes would require careful validation.
- Public functions expose low-level topology primitives such as node add/move/free; misuse without holding the scheduler lock can corrupt state.
- Header declarations do not encode locking requirements, so callers must follow implementation comments.
- Rate-limit constants define firmware encoding bounds. Incorrect changes can silently misprogram bandwidth profiles.

## Test/Build Signals
- Compile checks should confirm all declarations match `ice_sched.c` definitions and all included types are visible via `ice_common.h`.
- Runtime validation should exercise both five-layer and nine-layer scheduler devices, RL burst size limits, aggregator replay, and VSI/queue bandwidth controls.
- Static analysis should focus on lock annotations, pointer nullability, and array bounds involving scheduler layer numbers.
