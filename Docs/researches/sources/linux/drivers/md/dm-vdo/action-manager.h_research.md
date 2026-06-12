# Research: sources/linux/drivers/md/dm-vdo/action-manager.h

## Purpose

This header declares the VDO action-manager interface. It describes the callback model for applying administrative actions across multiple zones, forward-declares `struct action_manager`, and exposes creation, scheduling, and query functions.

## Important APIs/Data Structures

- `vdo_zone_action_fn` is an asynchronous per-zone callback receiving context, zone number, and parent completion.
- `vdo_action_preamble_fn` is an asynchronous initiator-thread callback that runs before zone actions.
- `vdo_action_conclusion_fn` is a synchronous initiator-thread callback that returns a VDO status after all zone work.
- `vdo_action_scheduler_fn` lets a manager schedule default follow-up work.
- `vdo_zone_thread_getter_fn` maps a zone number to the thread id that must run that zone's action.
- Public functions include `vdo_make_action_manager()`, `vdo_get_current_manager_operation()`, `vdo_get_current_action_context()`, `vdo_schedule_default_action()`, `vdo_schedule_action()`, `vdo_schedule_operation()`, and `vdo_schedule_operation_with_context()`.

## Control Flow

- Callers construct a manager with the zone count, zone-thread getter, initiator thread id, shared context, optional default scheduler, and `struct vdo` used for completion initialization.
- Scheduled actions consist of optional preamble, optional zone action, optional conclusion, and optional parent completion. At least one callback must be meaningful by contract.
- `vdo_schedule_action()` uses the generic operating admin state, while the operation variants allow callers to associate a specific `admin_state_code` and optional action-specific context.
- Callers can query current operation and current action context while an action is active.

## Dependencies

- Includes `admin-state.h` for operation codes and `types.h` for zone and thread id types.
- Uses `struct vdo_completion` and `struct vdo` declarations supplied by included VDO headers.
- Implemented by `action-manager.c`.

## Integration Points

- Components with per-zone state use this API to serialize administrative work and dispatch zone-specific callbacks on the correct VDO threads.
- The operation-aware scheduling functions integrate with VDO's admin-state machine so larger lifecycle operations can reject overlapping work.
- Parent completions connect action-manager work to higher-level asynchronous VDO operations.

## Risks

- The header notes that actions may only be submitted from a single initiator thread; callers that ignore this can violate implementation assumptions.
- Only one pending action is supported, so clients must handle `false` returns and possible `VDO_COMPONENT_BUSY` completion results.
- Callback ownership is asynchronous: preamble and zone actions must finish the provided completion exactly once for progress.
- Passing a zone-thread getter inconsistent with the component's actual threading model can create hard-to-debug ordering bugs.

## Test/Build Signals

- Build signal: users of this header should compile without seeing the private `struct action_manager` definition.
- API signal: scheduling wrappers should accept NULL optional callbacks where the implementation substitutes no-ops, while still requiring a useful action by caller convention.
- Behavioral signal: component tests should verify one-at-a-time operation semantics, parent completion results, action-specific context visibility, and thread-affinity dispatch.
