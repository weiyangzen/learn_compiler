# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc.h

## Purpose
This header defines the main `intel_guc` state object and public GuC service API used across i915 GT and UC code.

## Important APIs/Data Structures
`struct intel_guc` aggregates firmware, log, CT, SLPC, submission, ADS, capture, interrupt, send-register, TLB invalidation, and message-mask state. `struct intel_guc_tlb_wait` stores TLB invalidation wait metadata. Macros convert versions and define GuC GGTT bounds. Inline helpers cover send wrappers, event handling, GGTT offset calculation, status predicates, interrupt dispatch, sanitize, and message-mask toggles.

## Control Flow
Inline flow routes `intel_guc_send_and_receive()` and `intel_guc_send_busy_loop()` to CT transport, dispatches G2H events, checks firmware readiness, and invokes configured interrupt callbacks. Larger lifecycle flow is implemented in `intel_guc.c` and companion modules.

## Dependencies
It includes numerous GuC subsystem headers: capture, CT, firmware interface, log, RC, SLPC, submission, UC firmware, and workqueue. It also depends on i915 request/context/engine types.

## Integration Points
The struct is embedded in GT UC state and is referenced by ADS, CT, submission, SLPC, HuC auth, GSC helpers, debugfs, reset, and TLB invalidation paths.

## Risks
Because this is a central shared state container, layout and lock ownership changes can affect many subsystems. Inline status helpers depend on `intel_uc_fw` status transitions and GuC submission state being accurate.

## Test/Build Signals
Build signal is broad compilation of i915 UC code. Runtime signals include correct readiness checks, CT send/receive behavior, interrupt enable/disable sequencing, and TLB invalidation completion.
