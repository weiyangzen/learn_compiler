# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_actions_slpc_abi.h

## Purpose
This header defines the GuC SLPC firmware ABI for shared data, power/frequency override parameters, task state, SLPC events, power profiles, and host-to-GuC SLPC/GuCRC actions.

## Important APIs/data structures
Constants describe cacheline/page sizing, override parameter storage, and total shared-data layout. Enums define task enable state, global SLPC state, parameter IDs, media ratio modes, GuCRC modes, SLPC events, and power profiles. `struct slpc_task_state_data`, `struct slpc_shared_data_header`, `struct slpc_override_params`, and `struct slpc_shared_data` model the firmware shared memory page. Message macros define `GUC_ACTION_HOST2GUC_PC_SLPC_REQUEST` and `GUC_ACTION_HOST2GUC_SETUP_PC_GUCRC`.

## Control flow
The host maps or fills SLPC shared data, sets/unsets override parameters using the bitfield and values array, and sends SLPC event requests with event ID, argument count, and optional event data. GuCRC setup uses a fast request action with host-control or firmware-control values.

## Dependencies
The header includes `<linux/types.h>` and uses register bitfield macros plus GuC HXG message field macros from including contexts. It is tied to GuC PC/SLPC firmware layout.

## Integration points
Xe GuC power-control code uses this ABI to initialize SLPC, tune GT frequency limits, query task state, set power profiles, control media ratios, and configure GuCRC behavior.

## Risks
Shared-memory layout is size- and cacheline-sensitive; padding constants must match firmware expectations. There is a likely typo-like macro reference in the max message length expression (`HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN`) that deserves compile coverage from consumers. Parameter IDs and event argument counts must be validated by callers.

## Test/build signals
Build signals include Xe GuC power-control users compiling this header. Runtime signals include SLPC reset, parameter set/unset, task-state query, frequency limit changes, power profile selection, GuCRC setup, and firmware rejection of malformed event messages.
