# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_queue.h

## Purpose
`iris_hfi_queue.h` defines the shared memory queue ABI between the Iris host driver and firmware. It documents queue sizes, memory layout, queue IDs, queue/table header fields, and queue operation prototypes.

## Important APIs/data structures
Important constants are `IFACEQ_MAX_BUF_COUNT`, `IFACE_MAX_PARALLEL_SESSIONS`, `IFACEQ_MAX_PKT_SIZE`, `SFR_SIZE`, and `IFACEQ_QUEUE_SIZE`. Key types are `enum iris_iface_queue`, `struct iris_hfi_queue_header`, `struct iris_hfi_queue_table_header`, and `struct iris_iface_q_info`. Public APIs initialize/deinitialize queues and read/write command, message, and debug packets.

## Control flow
The header is declarative but encodes the firmware-visible layout: a queue table header followed by command, message, and debug queue headers and ring buffers. Firmware and host coordinate through read/write indices, request bits, and interrupt-status fields.

## Dependencies
It forward-declares `struct iris_core` and expects standard kernel size macros/types from included contexts.

## Integration points
Core state owns the three `iris_iface_q_info` objects. HFI command files send packets with `iris_hfi_queue_cmd_write*()`, and response handlers drain message/debug queues with the read helpers.

## Risks
The struct layouts and constants are firmware ABI. Changing sizes, field order, alignment, or queue IDs can break boot or packet exchange. `IFACEQ_QUEUE_SIZE` also determines DMA allocation size and ring arithmetic.

## Test/build signals
Runtime boot is the primary signal: firmware must accept queue table addresses, commands must produce responses, debug logs must drain, and SFR allocation must remain 4K aligned.
