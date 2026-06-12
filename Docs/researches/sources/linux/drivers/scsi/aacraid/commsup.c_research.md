# Research: sources/linux/drivers/scsi/aacraid/commsup.c

## Purpose

`commsup.c` contains the shared host/adapter communication support for the AAC RAID driver. It owns FIB allocation and DMA mapping, legacy producer/consumer queue helpers, synchronous and asynchronous FIB submission, adapter event handling, reset orchestration, AIF processing, host rescans, command-thread background work, and common IRQ acquisition/freeing for SRC and non-SRC variants.

## Important APIs and Data Structures

- FIB lifecycle APIs: `aac_fib_setup`, `aac_fib_alloc_tag`, `aac_fib_alloc`, `aac_fib_free`, `aac_fib_init`, `aac_fib_complete`, and `aac_fib_map_free`.
- Send paths: `aac_fib_send` for classic FIB commands and `aac_hba_send` for native HBA SCSI command requests.
- Queue helpers: `aac_queue_get`, `aac_consumer_get`, and `aac_consumer_free` manipulate `struct aac_queue`, `struct aac_entry`, producer/consumer headers, and `numpending`.
- Adapter completion API: `aac_fib_adapter_complete` returns adapter-originated FIBs to firmware on legacy queue transports.
- Event/reset APIs: `aac_reset_adapter`, `_aac_reset_adapter`, `aac_scan_host`, `aac_src_reinit_aif_worker`, `aac_command_thread`, `aac_acquire_irq`, and `aac_free_irq`.
- Core structures used are `struct aac_dev`, `struct fib`, `struct hw_fib`, `struct aac_fibhdr`, `struct aac_aifcmd`, `struct aac_fib_context`, `struct aac_hba_cmd_req`, `struct aac_hba_tm_req`, and `struct aac_hba_reset_req`.

## Control Flow

Probe-time setup calls `aac_fib_setup`, which allocates coherent DMA memory for hardware FIBs, aligns the region, initializes each `struct fib`, assigns MSI-X vectors, and reserves management FIBs on `dev->free_fib`. Classic requests call `aac_fib_init`, populate payload data, then call `aac_fib_send`; native HBA SCSI requests call `aac_hba_send`. Both send paths update FIB state, enforce management-FIB limits for waits, then dispatch through `aac_adapter_deliver`, which is selected by adapter-specific files.

Legacy queue transports use `aac_queue_get` to reserve producer entries and notify firmware. Completions arrive through `dpcsup.c` or message interrupt paths and eventually call `aac_fib_complete`/`aac_fib_free` or complete `fibptr->event_wait`. Adapter-originated events are queued to `HostNormCmdQueue.cmdq` and processed by `aac_command_thread`, which drains AIFs, handles configuration notifications, fans events out to open FIB contexts, and periodically sends host time/wellness commands.

Reset enters through `aac_reset_adapter`, blocks the SCSI host, optionally sends shutdown, then calls `_aac_reset_adapter` under the host lock. The lower reset path disables interrupts, may stop the command thread, invokes the adapter-specific restart callback, completes waiting FIBs, tears down IRQ/DMA/ioremap resources, re-runs the adapter init function from `aac_get_driver_ident`, refreshes adapter/container state, completes outstanding SCSI commands with `DID_RESET`, and schedules a bus rescan.

## Dependencies

This file depends on Linux DMA, PCI, SCSI midlayer, spinlock, mutex/completion, kthread, time, delay, and interrupt APIs. It depends heavily on declarations and macros from `aacraid.h`, including queue IDs, FIB states, AIF constants, adapter operation wrappers, device option bits, and allocation wrappers such as `kzalloc_obj`/`kmalloc_obj`. It calls into functions defined elsewhere in the driver, including SCSI command callbacks, ioctl/FIB context helpers, adapter information/configuration routines, shutdown helpers, and SAFW scan workers.

## Integration Points

- Adapter miniports install `dev->a_ops.adapter_deliver`, `adapter_sync_cmd`, `adapter_restart`, `adapter_ioremap`, and interrupt callbacks that this shared layer calls indirectly.
- `linit.c` calls `aac_fib_setup` via adapter initialization and starts `aac_command_thread` after probe.
- `dpcsup.c`, `rx.c`, and `src.c` feed completions and AIFs into `aac_intr_normal`, `aac_response_normal`, or the event queue consumed here.
- SCSI device visibility is updated through `scsi_add_device`, `scsi_remove_device`, `scsi_rescan_device`, `scsi_scan_host`, and SAFW-specific scan helpers.
- Reset and suspend/resume paths depend on `aac_acquire_irq` and `aac_free_irq` matching the interrupt mode chosen by the adapter initialization path.

## Risks

- FIB lifetime is delicate: callbacks may free a FIB, synchronous waiters may mark `done == 2`, and timeout flags intentionally suppress later completions.
- Queue producer/consumer indexes are shared with firmware and require correct endian handling, wrap logic, and interrupt moderation decisions.
- Reset tears down and rebuilds many resources while commands may be completing; incorrect ordering can cause use-after-free, missed completions, or lost SCSI host unblock.
- AIF handling mixes device add/remove/rescan decisions with time-window heuristics, so stale `config_waiting_on` or delayed events can expose or hide devices incorrectly.
- Native HBA and classic FIB paths share the same pool but use different header formats and completion rules.
- `aac_send_hosttime` stores seconds in a 32-bit firmware field and notes a year-2106 overflow.

## Test and Build Signals

Build signals include successful compilation of this file against `aacraid.h` and all adapter variants, especially callback signatures in `dev->a_ops` and SCSI API changes. Runtime signals include successful probe FIB setup, no queue-full warnings under I/O, correct interrupt completion accounting, AIF-driven add/remove/rescan behavior, reset recovery without leaked IRQs/DMA memory, command-thread shutdown on remove, and successful suspend/resume or PCI error recovery on SRC hardware.
