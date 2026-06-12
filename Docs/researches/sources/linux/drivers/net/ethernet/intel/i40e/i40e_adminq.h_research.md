# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_adminq.h

## Purpose
i40e Admin Queue interface header. It defines descriptor access macros, AdminQ ring and command/event structures, AdminQ global state, firmware error-to-errno conversion, queue constants, and the direct command descriptor initializer declaration.

## Important APIs/Data Structures
- `I40E_ADMINQ_DESC(R, i)` indexes a `struct libie_aq_desc` in a ring descriptor buffer; `I40E_ADMINQ_DETAILS(R, i)` indexes ASQ command details.
- `struct i40e_adminq_ring` stores descriptor DMA memory, command/buffer memory, per-entry ASQ/ARQ buffer info, queue count, ARQ buffer length, and ring indices.
- `struct i40e_asq_cmd_details` carries callback, cookie, flag overrides, async/postpone booleans, and optional writeback descriptor pointer.
- `struct i40e_arq_event_info` is the caller-facing receive event descriptor plus payload buffer metadata.
- `struct i40e_adminq_info` owns ASQ/ARQ rings, queue sizes, buffer sizes, firmware/API versions, mutexes, and last AdminQ statuses.
- `i40e_aq_rc_to_posix()` maps firmware AdminQ return codes to Linux negative errno values.

## Control Flow
- This header does not execute queue flow, but its structures are mutated by `i40e_adminq.c` during initialization, command submission, completion cleaning, event receive, and shutdown.
- The inline return-code mapper first bounds-checks the firmware code, then returns the corresponding errno or `-ERANGE`.

## Dependencies
- Includes `linux/mutex.h`, `i40e_alloc.h`, and `i40e_adminq_cmd.h`.
- Depends on `struct libie_aq_desc`, `enum libie_aq_err`, i40e DMA/virtual memory wrappers, and Linux errno definitions.

## Integration Points
- Included by lower-level i40e hardware/prototype headers and AdminQ implementation code.
- ASQ command details provide callback/cookie integration for asynchronous AdminQ users.
- ARQ event info is the service/interrupt side handoff for firmware events.

## Risks
- Descriptor macros cast raw virtual memory; descriptor buffers must be correctly allocated and aligned before use.
- Queue counts and `next_to_use` / `next_to_clean` are 16-bit ring indices and must stay within allocated descriptor counts.
- `i40e_aq_rc_to_posix()` ignores `aq_ret` despite accepting it; callers should not assume handler errors override firmware status through this helper.
- The command detail structure stores callback as `void *`, so implementation code must cast consistently to the expected callback type.

## Test/Build Signals
- Compile signals include successful use of ring/detail macros and structures by `i40e_adminq.c`.
- Runtime signals include correct descriptor indexing, command detail callback execution during ASQ cleanup, ARQ event payload copying, and sensible errno mapping for AdminQ status codes.
