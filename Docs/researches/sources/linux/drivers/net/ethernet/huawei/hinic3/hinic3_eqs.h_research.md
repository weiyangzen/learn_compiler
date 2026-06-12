# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.h

## Purpose
Declares the HINIC3 AEQ/CEQ event queue interface and shared event data structures. It is the contract between hardware-device initialization, mailbox/management message delivery, command queue completions, and the event queue implementation.

## Important APIs/Data Structures
Key constants define maximum AEQs/CEQs, page limits, element sizes, default queue length, IRQ name length, and sleep bounds. `enum hinic3_eq_type`, `enum hinic3_eq_intr_mode`, and `enum hinic3_eq_ci_arm_state` describe queue type and arm semantics. `struct hinic3_eq` stores queue pages, IDs, indices, wrap state, IRQ/MSI-X state, AEQ work, and soft interrupt timestamp. `struct hinic3_aeq_elem` is a 60-byte payload plus descriptor. `struct hinic3_aeqs` and `struct hinic3_ceqs` hold callback arrays and queue arrays.

## Control Flow
Callers initialize AEQs and CEQs by passing desired queue counts and allocated MSI-X entries. Event consumers register callbacks by event ID; the implementation stores callbacks in per-device arrays and invokes them when queue elements arrive. Free paths unregister callbacks and release queues.

## Dependencies
The header depends on Linux interrupt definitions, `hinic3_hw_cfg.h` for MSI-X entries/capability context, and queue page declarations from `hinic3_queue_common.h`.

## Integration Points
`hinic3_hwdev.c` owns queue lifecycle. `hinic3_mbox.c` registers mailbox AEQ handling for `HINIC3_MBX_FROM_FUNC`; `hinic3_mgmt.c` handles `HINIC3_MSG_FROM_FW`; command queue code registers against `HINIC3_CMDQ`.

## Risks
Callback arrays are indexed by firmware-provided event IDs, so bounds checks in the implementation are required. Queue lengths and element sizes are hardware ABI values; changing them requires matching firmware/register support.

## Test/Build Signals
Compile-time users validate the callback typedefs and structure declarations. Runtime signals include successful AEQ/CEQ init logs, mailbox responses, firmware events, and CMDQ completions after MSI-X enablement.
