# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_protocol.h

## Purpose
This header defines IOSM protocol shared-memory layout, doorbell/IRQ constants, message-ring sizing/timeouts, protocol object state, and exported protocol APIs.

## Important APIs/Data Structures
`struct ipc_protocol_context_info` is the CP-visible set of physical addresses for AP shared memory. `struct ipc_protocol_device_info` stores execution stage, IPC status, and sleep notification. `struct ipc_protocol_ap_shm` lays out context info, device info, head/tail arrays, and message ring. `struct iosm_protocol` owns the coherent memory, PM instance, PCIe/IMEM references, response ring, and old message tail. APIs cover task-queue message send, synchronous message send, suspend/resume, sleep notification handling, doorbell triggering, init/deinit, and sleep notification string lookup.

## Control Flow
Protocol users prepare message-ring entries, trigger HPDA updates, receive completions through response ring slots, read CP status/stage from shared memory, and coordinate sleep state through embedded PM.

## Dependencies
It includes IMEM, PM, and protocol ops headers. The message ring uses `union ipc_mem_msg_entry` and `struct ipc_rsp` from protocol ops.

## Integration Points
This header is central to IMEM, MUX, MMIO, PM, IRQ doorbell identifiers, and PCIe suspend/resume paths.

## Risks
Shared-memory layout is CP firmware ABI. Changing field order, alignment, message entry count, or timeout semantics can break IPC negotiation.

## Test/Build Signals
Compile signals catch protocol ops mismatches. Runtime signals are CP consuming context info, message completions, valid status/stage reads, and successful host sleep enter/exit messaging.
