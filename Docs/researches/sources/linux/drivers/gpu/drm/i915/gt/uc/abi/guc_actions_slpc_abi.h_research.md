# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_slpc_abi.h

## Purpose
This ABI header defines GuC SLPC shared-memory layout, parameter IDs, task state fields, frequency request structures, power profiles, and the host-to-GuC SLPC request message format.

## Important APIs/Data Structures
Important structures are `slpc_task_state_data`, `slpc_shared_data_header`, `slpc_override_params`, `slpc_shared_data`, `slpc_context_frequency_request`, and `slpc_optimized_strategies`. Enums cover global SLPC state, parameter IDs, media ratio modes, GuCRC modes, events, and power profiles.

## Control Flow
No code executes here. Runtime SLPC code fills shared data, toggles override bits/values, and sends `GUC_ACTION_HOST2GUC_PC_SLPC_REQUEST` messages using the event ID and argument fields defined in this file.

## Dependencies
It depends on Linux integer types and bit macros. It also references HXG request field names provided by the GuC message ABI.

## Integration Points
The definitions are consumed by i915 SLPC power-management code and by GuC firmware. The two-page shared-data shape and event IDs are the cross-boundary contract.

## Risks
Packed layout, cacheline sizing, and bitfield semantics must match firmware exactly. There is a suspicious macro spelling in `HOST2GUC_PC_SLPC_REQUEST_MSG_MAX_LEN` that references `HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN`, so users of that macro need build coverage.

## Test/Build Signals
Build signal is successful compilation of SLPC users. Runtime signals include SLPC reaching `SLPC_GLOBAL_STATE_RUNNING`, task-state bits reflecting enabled tasks, and successful parameter set/unset events.
