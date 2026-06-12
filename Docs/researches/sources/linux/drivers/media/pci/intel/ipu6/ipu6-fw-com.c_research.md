# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-fw-com.c

## Purpose
This file implements the generic IPU6 firmware communication layer. It allocates shared DMA memory for syscom configuration and token queues, writes boot parameters for firmware startup, and provides ring-buffer token APIs for host-to-firmware and firmware-to-host messages.

## Important APIs/data structures
Public APIs are `ipu6_fw_com_prepare()`, `ipu6_fw_com_open()`, `ipu6_fw_com_close()`, `ipu6_fw_com_release()`, `ipu6_fw_com_ready()`, `ipu6_send_get_token()`, `ipu6_send_put_token()`, `ipu6_recv_get_token()`, and `ipu6_recv_put_token()`. Internal ABI structures include `ipu6_fw_sys_queue`, `ipu6_fw_sys_queue_res`, `ipu6_fw_syscom_config`, and `ipu6_fw_com_context`. Queue state uses firmware-visible read/write register offsets in subsystem DMEM.

## Control flow
Prepare validates callbacks, allocates a context and one large IPU6 DMA buffer, lays out syscom config, input queue descriptors, output queue descriptors, firmware-specific data, input token buffers, and output token buffers, then initializes queue metadata and flushes the DMA buffer. Open writes TUNIT disable magic, checks cell readiness, writes syscom command/state boot parameters, publishes the config IOVA, and starts the firmware cell. Close requests inactive state if firmware is ready. Release frees the DMA buffer after optional cell readiness verification. Token get/put functions inspect firmware DMEM read/write indices, return the next available token slot, and advance the relevant index.

## Dependencies
It depends on Linux I/O accessors, overflow-safe size helpers, DMA mapping through `ipu6_dma_alloc/free`, and local IPU6 bus and firmware-com headers. Callers provide hardware-specific `cell_ready` and `cell_start` callbacks.

## Integration points
`ipu6-fw-isys.c` builds an ISYS-specific queue configuration on top of this generic layer. The buttress boot-parameter registers are used to pass syscom state and config addresses to firmware. DMA allocation uses the IPU6 MMU mapping layer so firmware can access queues by IPU6 IOVA.

## Risks
Queue layout is ABI-sensitive and depends on exact token sizes and queue counts. The ring buffers reserve one slot to distinguish full from empty; callers must handle `NULL` tokens as backpressure. There is no locking in token get/put, so caller context must serialize access per queue. `ipu6_fw_com_release()` can fail if forced release is not requested and the cell is not ready.

## Test/build signals
Build signals include successful export/linkage in the `INTEL_IPU6` namespace. Runtime signals include firmware reaching syscom READY, send queues accepting tokens, receive queues producing responses, and close/release completing without timeout.
