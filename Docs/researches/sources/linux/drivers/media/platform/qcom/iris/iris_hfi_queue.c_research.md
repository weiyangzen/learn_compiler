# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_queue.c

## Purpose
`iris_hfi_queue.c` implements host-firmware shared ring queues for commands, messages, and debug logs. It allocates queue memory, initializes firmware-visible headers, writes command packets, reads response/debug packets, and tears queues down.

## Important APIs/data structures
Exports are `iris_hfi_queues_init()`, `iris_hfi_queues_deinit()`, `iris_hfi_queue_cmd_write_locked()`, `iris_hfi_queue_cmd_write()`, `iris_hfi_queue_msg_read()`, and `iris_hfi_queue_dbg_read()`. It manipulates `struct iris_iface_q_info`, `struct iris_hfi_queue_header`, `struct iris_hfi_queue_table_header`, `core->command_queue`, `core->message_queue`, `core->debug_queue`, and SFR memory.

## Control flow
Queue init allocates one aligned DMA region for queue table plus three queues and one SFR buffer, initializes per-queue headers, fills the table header, and writes SFR size for firmware. Write computes available ring space from read/write indices, copies the packet with wraparound handling, uses memory barriers before publishing the write index, and raises a VPU interrupt. Reads detect empty queues, set receive request flags, validate packet size against `IFACEQ_CORE_PKT_SIZE`, copy with wraparound, update read index, and use memory barriers. Public command writes optionally wrap runtime PM and `core->lock`.

## Dependencies
It depends on runtime PM, DMA APIs, `iris_core.h`, `iris_hfi_queue.h`, and VPU interrupt helpers from `iris_vpu_common.h`.

## Integration points
All HFI command implementations write through this file. IRQ response handlers read message/debug queues through it. Core init/deinit owns queue allocation around firmware boot.

## Risks
Ring index arithmetic and byte/word conversions must stay exact. Packet size validation protects the fixed `core->response_packet`; missing validation could overrun response storage. Queue writes reject deinit/error core states, so callers must handle failures during recovery.

## Test/build signals
Signals include successful firmware boot, command queue interrupts, response queue draining, debug queue logging, no `queue full` errors under normal load, no malformed packet handling regressions, and clean DMA free on deinit/failure.
