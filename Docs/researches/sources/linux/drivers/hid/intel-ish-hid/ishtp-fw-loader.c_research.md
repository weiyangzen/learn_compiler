# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp-fw-loader.c

## Purpose
This file implements an optional ISHTP client that loads Intel ISH firmware from the host filesystem into the ISH shim loader, using either ISHTP-fragment transfer or a direct DMA transfer mode, then starts the main firmware.

## Important APIs/Data Structures
- Loader protocol commands are `LOADER_CMD_XFER_QUERY`, `LOADER_CMD_XFER_FRAGMENT`, and `LOADER_CMD_START`.
- Loader messages include `loader_msg_hdr`, query/query-response structures, transfer fragment structures for ISHTP and DMA, and `loader_start`.
- `struct response_info` tracks the caller-provided response buffer, size, error, received flag, and wait queue.
- Loader-local `struct ishtp_cl_data` stores the ISHTP client, client device, response state, reset/load work, retry flag, and retry count.
- `loader_ishtp_cl_driver` binds the loader GUID and implements probe/remove/reset.
- Module parameter `dma_buf_size_limit` caps direct DMA buffer allocation.

## Control Flow
Probe allocates client state and an ISHTP client, initializes response wait queue and work items, establishes a loader connection, takes a device reference, resets retry count, and schedules firmware loading work. Firmware loading reads the platform `firmware-name` property, requests `intel/<firmware-name>`, queries loader capabilities, chooses direct DMA if available or ISHTP transfer otherwise, sends all fragments, and finally sends the start command.

`loader_cl_send()` sends one command, waits up to `ISHTP_SEND_TIMEOUT` for `process_recv()` to validate and copy the response, then returns the response size or error. ISHTP transfer copies firmware chunks into a 3968-byte shim buffer. Direct DMA allocates a coherent buffer bounded by firmware size, shim capability, and module parameter, flushes cache for each chunk, and sends physical address metadata. Retryable errors trigger ISH hardware reset up to `MAX_LOAD_ATTEMPTS`.

## Dependencies
- Linux firmware loader, module, PCI device access, property API, DMA allocation, cache flush, and workqueue APIs.
- ISHTP client interface from `linux/intel-ish-client-if.h`.
- ISHTP bus helpers for device references, workqueue, PCI device access, reset, RX buffer retrieval, and connection management.
- Platform firmware property `firmware-name`.

## Integration Points
- Registers as ISHTP client `ish-loader` for the loader GUID.
- Relies on the PCI ISH driver to expose firmware generation properties and reset operations.
- Uses ISHTP client send/RX ring APIs and recycles RX buffers after responses.
- `MODULE_FIRMWARE()` entries in PCI glue advertise candidate firmware paths.

## Risks
- Firmware loading is asynchronous work; remove must cancel load work before reset work because load can schedule reset.
- Direct DMA uses cache flush and physical address exchange with firmware; cache coherency assumptions are platform-sensitive.
- `firmware-name` is mandatory for this loader path, so missing device properties prevent loading.
- Protocol mismatch or invalid responses are not always retryable, while allocation or transport errors can reset the whole ISH subsystem.
- Chunk-size calculations must remain cacheline-aligned and nonzero after applying `dma_buf_size_limit`.

## Test/Build Signals
- Builds as `intel-ishtp-loader.o` under `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER`.
- Runtime logs report missing firmware-name, request_firmware failures, loader capability mismatches, transfer mode selection problems, retries, and final load success.
- Module parameter `dma_buf_size_limit` provides a test knob for DMA chunk sizing.
