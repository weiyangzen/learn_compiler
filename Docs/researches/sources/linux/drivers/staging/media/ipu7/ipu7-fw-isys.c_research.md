# Research: sources/linux/drivers/staging/media/ipu7/ipu7-fw-isys.c

## Purpose
Implements the ISYS firmware-facing layer for syscom queue setup, subsystem config allocation, firmware open/close, sending stream commands, receiving responses, and debug dumping ISYS payloads.

## Important APIs/Data Structures
Uses `ipu7_insys_send_queue_token`, `ipu7_insys_resp`, `ipu7_insys_config`, and `syscom_queue_config`. Public functions include `ipu7_fw_isys_init/release/open/close`, simple and complex command senders, response get/put, and stream/buffer-set dump helpers.

## Control Flow
Initialization allocates a syscom context, sizes output message/log/reserved queues and input device/stream queues, allocates the ISYS config in IPU DMA memory, initializes syscom logging and disabled watchdog values, reads the ISYS frequency from buttress, flushes the config, chooses message major version by hardware generation, and initializes boot config. Complex commands optionally flush payload cache, obtains a per-stream input message token, fills DMA address, CPU handle, send type, stream id, and flags, returns the token, and wakes the IS uC. Open and close delegate to boot start/stop. Response helpers get/put output queue tokens.

## Dependencies
Uses cache flush, device/DMA APIs, ISYS config and ISYS ABI headers, IPU7 boot/bus/DMA/syscom/buttress/platform helpers, and `ipu7-isys.h`.

## Integration Points
Higher-level ISYS stream code uses this file to open firmware, send stream-open/capture/flush/close commands, and consume responses. It depends on `ipu7-boot.c` for boot and `ipu7-syscom` for token queues.

## Risks
Stream handle is used as an offset into input message queues; range checking is only implicit in syscom token acquisition. Payload cache flushing relies on callers passing correct CPU pointer and size. Release must be called on all init failures to free DMA config and boot config.

## Test/Build Signals
Runtime signals include successful `ipu7_fw_isys_init()`, firmware reaching READY on open, command token availability, IS uC wakeup, and valid responses from `IPU_INSYS_OUTPUT_MSG_QUEUE`.
