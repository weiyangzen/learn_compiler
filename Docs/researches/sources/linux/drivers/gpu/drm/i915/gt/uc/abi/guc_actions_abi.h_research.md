# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_abi.h

## Purpose
This ABI header defines GuC action identifiers and message-field layouts for host-to-GuC commands, including self configuration, CTB control, scheduling, HuC auth, TLB invalidation, and crash/capture notifications.

## Important APIs/Data Structures
Key definitions include `GUC_ACTION_HOST2GUC_SELF_CFG`, `GUC_ACTION_HOST2GUC_CONTROL_CTB`, `enum intel_guc_action`, RC/preempt/report/sleep status enums, logging-control bits, state-capture status, and TLB invalidation type/mode fields.

## Control Flow
The header has no control flow. It defines how callers construct HXG/MMIO requests and interpret response fields; implementation code sends these actions through MMIO or CTB transport.

## Dependencies
It relies on `guc_messages_abi.h` field definitions and Linux `REG_GENMASK`/`REG_BIT` style macros from including contexts.

## Integration Points
`intel_guc.c`, CTB code, submission code, SLPC, HuC authentication, and capture handling use these numeric action IDs as the contract with GuC firmware.

## Risks
ABI values are firmware-facing and cannot be changed casually. Incorrect length or field masks can make commands fail, produce protocol errors, or misconfigure firmware features.

## Test/Build Signals
Build signal is successful use by GuC call sites. Runtime signals include successful MMIO/CTB responses, recognized self-config KLV counts, and correct TLB/capture/scheduler events.
