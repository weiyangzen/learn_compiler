# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_actions_abi.h

## Purpose
This header defines legacy and HXG-based GuC action IDs and payload field layouts used by the Xe driver for host-to-GuC and GuC-to-host communication.

## Important APIs/data structures
It defines HXG field macros for `GUC_ACTION_HOST2GUC_SELF_CFG` and `GUC_ACTION_HOST2GUC_CONTROL_CTB`, including request/response lengths and data masks. `enum xe_guc_action` lists action IDs for preemption, engine reset, doorbells, log flushing, scheduling, context registration, CTB registration, G2G registration, HuC auth, HW config, page fault/reclaim, TLB invalidation, crash/exception notification, and test G2G messages. Additional enums define preempt options, context registration parameter offsets, report/sleep/capture statuses, TLB invalidation types/modes, and G2G types.

## Control flow
Callers encode action IDs and payload words according to the offsets and masks, send them through MMIO HXG or CTB transport depending on the action, and decode response or notification status. Context registration uses the offset enums to populate ordered data words. TLB invalidation combines type, mode, and optional cache flush flag.

## Dependencies
This header relies on GuC HXG message macros and kernel register bit macros provided by including headers. It is a firmware ABI and does not implement transport itself.

## Integration points
Xe GuC submission, scheduling, CTB control, page fault/reclaim, TLB invalidation, logging, G2G, HuC, and SR-IOV communication code include this header to share action IDs and field definitions.

## Risks
Action IDs and field offsets are firmware ABI and must stay synchronized with GuC firmware. The self-config and CTB control messages use MBZ fields that callers must zero. TLB lite invalidation has strict correctness requirements around stale translations and in-flight transactions.

## Test/build signals
Build signals are all Xe GuC users compiling. Runtime signals include context registration, scheduler policy updates, CTB enable/disable, TLB invalidation completion, page fault notification handling, log flush events, and GuC error notifications.
