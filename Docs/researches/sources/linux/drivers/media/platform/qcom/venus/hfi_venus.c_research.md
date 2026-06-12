# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_venus.c

## Purpose
`hfi_venus.c` implements the Venus HFI transport backend. It owns the DMA-backed shared queue table, command/message/debug queues, firmware boot and power-collapse sequences, interrupt handling, and the concrete `hfi_ops` methods used by higher-level session code.

## Important APIs/Data Structures
The public entry points are `venus_hfi_create()`, `venus_hfi_destroy()`, and `venus_hfi_queues_reinit()`. Internal transport state is held in `struct venus_hfi_device`, which tracks the core, IRQ status, power/suspend state, queue memory, SFR memory, completions, mutex, and packet buffers.

Queue structures include `struct hfi_queue_table_header`, `struct hfi_queue_header`, `struct mem_desc`, and `struct iface_queue`. The static `venus_hfi_ops` table implements core init/deinit/SSR, session lifecycle, ETB/FTB, buffer registration, property get/set, resume, suspend, and ISR callbacks.

## Control Flow
Creation allocates `venus_hfi_device`, initializes its lock, assigns `core->priv` and `core->ops`, and allocates/initializes shared queues. Power-on resumes hardware state, programs queue and SFR DMA addresses, boots the firmware CPU, and marks power enabled. Core init sends SYS_INIT, image-version, debug, power-control, idle, and UBWC properties.

Command submission builds HFI packets via packet helpers and writes them to the command ring with memory barriers and optional synchronous receive requests. Interrupt top half records and clears hardware interrupt state, then wakes the threaded ISR. The threaded ISR drains message packets, passes them to HFI message processing, handles selected system completions, and flushes debug output. Suspend prepares firmware power collapse, waits for idle/PC-ready state, halts AXI or v6 low-power paths, and powers off.

## Dependencies
The file depends on Linux DMA, interrupt, polling, delay, and device APIs. It includes HFI command/message definitions, Venus register offsets from `hfi_venus_io.h`, core state, and firmware helper routines. It relies on packet construction helpers and message processing routines outside this file set for command encoding and packet decoding.

## Integration Points
The generic HFI layer calls `venus_hfi_create()` to install `venus_hfi_ops` into `core->ops`. Decoder code reaches this backend through `hfi_session_*` wrappers. PM helpers call hardware state suspend/resume paths that this file coordinates with queue and firmware state. Message handling feeds decoder instance callbacks such as buffer done, event notify, and flush done.

## Risks
Queue read/write logic is concurrency and memory-order sensitive; incorrect barriers or index validation can corrupt command/message rings. Packet size checks cap messages at `IFACEQ_VAR_HUGE_PKT_SIZE`, so firmware ABI changes can drop packets. Suspend differs across v1, v3/v4, v6, Iris2, Iris2.1, and lite variants; variant mistakes can hang AXI halt or power collapse. `venus_hfi_destroy()` releases queues and disables IRQ, so teardown ordering must avoid IRQ access after free.

## Test/Build Signals
Build signals include successful linkage of all HFI ops callbacks. Runtime signals include firmware boot, SYS_INIT completion, image-version/debug messages, successful session init/start/stop, command queue writes without `-ENOSPC`, no queue `-EBADMSG` drops, clean runtime suspend/resume, and SFR output only on actual firmware error.
