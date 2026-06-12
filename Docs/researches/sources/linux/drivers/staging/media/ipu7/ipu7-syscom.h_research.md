# Research: sources/linux/drivers/staging/media/ipu7/ipu7-syscom.h

## Purpose
This header declares the IPU7 syscom queue context and token access APIs used for host-firmware communication. It abstracts queue memory layout, MMIO queue indices, and per-queue token metadata.

## Important APIs/Data Structures
- `struct syscom_queue_config` stores token array memory, queue size, token size in bytes, and ring capacity.
- `struct ipu7_syscom_context` stores input/output queue counts, queue configs, MMIO queue-index base, DMA address, host pointer, and total queue memory size.
- `ipu7_syscom_get_token()` and `ipu7_syscom_put_token()` implement token acquire/release semantics.
- `ipu7_syscom_get_queue_config()` locates queue parameter config records after the firmware syscom config header.

## Control Flow
The header has no executable control flow. Its context is populated by firmware setup code, then token helpers are called by command and response paths to move ring indices.

## Dependencies
It includes Linux integer types and forward-declares firmware syscom ABI config structures.

## Integration Points
`ipu7-syscom.c` implements the declared functions. ISYS firmware helper code stores a syscom context on the bus/device state and uses it to move messages between host memory queues and firmware-visible indices. ISR response handling depends on this layer through `ipu7_fw_isys_get_resp()` and `ipu7_fw_isys_put_resp()`.

## Risks
The queue context is a low-level shared-memory ABI; token size, capacity, and queue ordering must match firmware exactly. Missing synchronization at this layer would surface as command loss or stale responses, so callers must respect any higher-level locking/IRQ context requirements.

## Test/Build Signals
Compiler coverage checks declarations and ABI forward references. Runtime signals include firmware open/close command success, response queues draining during interrupts, and no ring index corruption during repeated stream start/capture/stop cycles.
