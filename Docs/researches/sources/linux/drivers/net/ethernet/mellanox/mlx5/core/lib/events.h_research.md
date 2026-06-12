# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/events.h

## Purpose
Declares mlx5 event helper APIs and port module event status/error classification used by mlx5 core event handling.

## Important APIs/Data Structures
Defines masks for module status and error type extraction. `enum port_module_event_status_type` covers plugged, unplugged, error, disabled, and count. `enum port_module_event_error_type` lists known cable/module error causes. `struct mlx5_pme_stats` stores status and error counters. APIs are `mlx5_get_pme_stats()` and `mlx5_notifier_call_chain()`.

## Control Flow
No runtime control flow is implemented here. Consumers call into the event implementation to retrieve counters or dispatch events on an mlx5 notifier chain.

## Dependencies
Includes `mlx5_core.h` and depends on `struct mlx5_core_dev` and `struct mlx5_events`.

## Integration Points
Used by LAG multipath and MPESW code to notify port affinity and multiport eswitch events. Core event handlers use the module enums and stats structure to expose port module event counts.

## Risks
Enum values map to firmware event encodings; changing them would break counter indexing. Stats arrays depend on the `_NUM` enum terminators. Notifier call-chain users must ensure data pointers match the event type.

## Test/Build Signals
Compile event consumers and verify array bounds against enum counts. Runtime tests should exercise module plug/unplug/error events, stats retrieval, and notifier dispatch to registered mlx5 listeners.
