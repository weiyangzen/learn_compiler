# Research: sources/linux/drivers/scsi/qla2xxx/qla_nx2.c

## Purpose

`qla_nx2.c` implements the ISP8044-specific runtime support for the qla2xxx driver. It handles direct and indirect register access, IDC lock coordination, flash and optrom reads/writes, firmware restart from flash, reset-template interpretation, device-state management, watchdog health checks, minidump capture, legacy interrupt handling, and abort/reset entry points.

The file is hardware-facing code. Its correctness depends on exact register sequencing, lock ownership, firmware template parsing, and careful transitions through shared device states used by multiple PCI functions.

## Important APIs/Data Structures

- Register access APIs: `qla8044_rd_reg()`, `qla8044_wr_reg()`, `qla8044_rd_direct()`, `qla8044_wr_direct()`, `qla8044_rd_reg_indirect()`, and `qla8044_wr_reg_indirect()` wrap BAR reads/writes and indirect CRB windowing through `QLA8044_WILDCARD`.
- IDC/driver-state APIs: `qla8044_idc_lock()`, `qla8044_idc_unlock()`, `qla8044_clear_drv_active()`, `qla8044_set_idc_dontreset()`, `qla8044_device_state_handler()`, and `qla8044_abort_isp()` coordinate multi-function reset participation.
- Flash/optrom APIs: `qla8044_read_optrom_data()` and `qla8044_write_optrom_data()` are the public optrom read/write paths; internal helpers lock flash, poll status, erase sectors, unprotect/protect flash, and write in buffer or dword mode.
- Reset-template APIs: `qla8044_read_reset_template()` loads and validates the flash reset template; `qla8044_process_reset_template()` interprets opcode entries using `struct qla8044_reset_entry_hdr` and related packed entry structures.
- Firmware restart helpers: `qla8044_restart()`, `qla8044_start_firmware()`, `qla8044_copy_bootloader()`, and `qla8044_check_cmd_peg_status()` stop, minidump, initialize, copy bootloader, request boot-from-flash, and verify PEG initialization.
- Health APIs: `qla8044_check_fw_alive()`, `qla8044_watchdog()`, and `qla8044_read_temperature()` monitor firmware heartbeat, device temperature, reset/quiesce states, and fatal firmware status.
- Minidump APIs: `qla8044_collect_md_data()` and `qla8044_get_minidump()` process firmware minidump templates with handlers for CRB, memory, ROM, cache, OCM, mux, queue, poll/read/write, DFE, MDIO, and PEX DMA entries.
- Interrupt API: `qla8044_intr_handler()` validates and clears legacy interrupt state, dispatches mailbox completions, async events, and response queues.

## Control Flow

Register access starts with direct BAR reads/writes or with `qla8044_set_win_base()`, which writes the per-function CRB window register and then reads/writes `QLA8044_WILDCARD`. Higher-level code uses these routines for every CRB, flash, reset, and minidump operation.

IDC lock acquisition loops on `QLA8044_DRV_LOCK`, records lock ownership in `QLA8044_DRV_LOCK_ID`, and after repeated timeout attempts may call `qla8044_lock_recovery()` to advertise force-unlock intent, claim recovery, unlock, and reacquire. Unlock verifies the current port owns the lock before releasing.

Firmware bootstrap flows through `qla8044_device_state_handler()`. It updates IDC registers, locks IDC, reads `QLA8044_CRB_DEV_STATE`, and switches over states: ready exits, cold bootstraps, initializing waits, need-reset enters reset handling, need-quiescent quiesces I/O, quiescent waits, and failed/default calls failure handling. Bootstrap checks whether firmware heartbeat advances; if not, it transitions to initializing, starts firmware, clears graceful reset state when needed, and marks the device ready.

Firmware restart executes stop sequence, optional minidump capture, init sequence, bootloader copy from flash to MS memory using aligned 128-bit MIU writes, sets `QLA8044_FW_IMAGE_VALID` for boot-from-flash, runs the start sequence, and polls `QLA8044_CMDPEG_STATE` for `PHAN_INITIALIZE_COMPLETE`.

Reset-template interpretation walks entries from the reset template buffer until sequence end or template end. Each opcode dispatches to list writes, read/write copies, polls, poll-write, read-modify-write, pause, poll-read, sequence end, or template end. Poll failures increment `vha->reset_tmplt.seq_error`.

Minidump collection validates allocated buffers, IDC graceful-reset state, and template checksum, stamps a timestamp, then walks template entries. It skips entries outside `ql2xmdcapmask`, dispatches by entry type, advances the output data pointer, and requires collected bytes to match `ha->md_dump_size` before marking `ha->fw_dumped` and posting a firmware-dump uevent.

The watchdog runs when reset/context-reset work is not already active. It checks heartbeat and temperature, detects device `NEED_RESET` or `NEED_QUIESCENT`, sets DPC flags, and wakes DPC. If firmware is hung, it inspects halt status and chooses unrecoverable, FCoE context reset, or ISP abort work.

## Dependencies

- Includes `<linux/vmalloc.h>` and `<linux/delay.h>` for allocation and timing.
- Includes `qla_def.h` and `qla_gbl.h` for qla2xxx host structures, flags, logging, global tunables, mailbox helpers, reset helpers, SCSI host operations, and external function declarations.
- Uses kernel APIs including `readl()`, `writel()`, `msleep()`, `mdelay()`, `udelay()`, `usleep_range()`, `jiffies`, `time_after_eq()`, `dma_alloc_coherent()`, `spin_lock_irqsave()`, `write_lock_irqsave()`, `scsi_block_requests()`, and PCI helpers.
- Depends on register and structure definitions from `qla_nx2.h` and shared NX definitions from `qla_nx.h`, especially device states, temperature helpers, minidump opcodes, MIU flags, and interrupt register layouts.

## Integration Points

- Entry points are called by the qla2xxx initialization, error recovery, watchdog, firmware dump, optrom, and interrupt paths.
- `struct qla_hw_data` supplies `nx_pcibase`, `iobase`, `pdev`, `portnum`, flash descriptor values, reset flags, minidump buffers, and operation callbacks.
- `struct scsi_qla_host` supplies online/init flags, DPC flags, request queue, host number, heartbeat counters, reset-template storage, and SCSI host pointer.
- External qla2xxx helpers used here include `qla2x00_abort_isp_cleanup()`, `qla2x00_quiesce_io()`, `qla8xxx_dev_failed_handler()`, `qla83xx_reset_ownership()`, `qla82xx_restart_isp()`, `qla82xx_set_reset_owner()`, `qla2x00_wait_for_chip_reset()`, `qla82xx_mbx_completion()`, `qla24xx_process_response_queue()`, and `qla2x00_async_event()`.
- Global tunables such as `ql2xmdenable`, `ql2xmdcapmask`, and `ql2xdontresethba` alter reset/minidump/IDC behavior.

## Risks

- IDC locking is shared across PCI functions; incorrect lock recovery or missing unlocks can deadlock reset coordination or allow concurrent flash/register access.
- Flash writing blocks SCSI requests, erases sectors, unprotects flash, and writes via low-level registers. Bad alignment, length, or failed protection restoration can corrupt optrom content.
- Reset-template processing trusts firmware-provided sizes and offsets after limited validation. A malformed template can drive indirect register writes or produce abrupt sequence ends.
- `qla8044_reset_seq_checksum_test()` treats `~sum` as success, which is unusual because the comment says checksum of zero indicates validity; behavior should be preserved unless validated against hardware/firmware expectations.
- Minidump data-size accounting only checks `data_collected > ha->md_dump_size` before processing an entry, so individual entry handlers must not overrun the allocated buffer.
- PEX DMA minidump capture depends on coherent DMA allocation, descriptor layout, DMA engine availability, and fallback to MIU reads. Failure paths should leave no outstanding DMA resources.
- Watchdog and interrupt paths run in constrained contexts. They mostly defer reset work through DPC flags, but any added sleeping or lock-taking in interrupt context would be unsafe.

## Test/Build Signals

- Build signals: qla2xxx module/kernel compilation should catch missing register macros, structure definitions, callback prototypes, and type mismatches.
- Reset/firmware runtime signals: logs for IDC lock recovery, reset-template checksum, bootloader copy, PEG initialization, and transitions to `QLA8XXX_DEV_READY` or `QLA8XXX_DEV_FAILED`.
- Flash/optrom signals: successful `qla8044_read_optrom_data()` reads, sector erase logs, buffer-mode writes with fallback to dword mode when needed, and no flash-status polling timeouts.
- Minidump signals: `qla8044_collect_md_data()` should validate template checksum, collect exactly `ha->md_dump_size`, mark `fw_dumped`, and post `QLA_UEVENT_CODE_FW_DUMP`; skipped entries or mismatch logs identify capture risks.
- Watchdog/error-recovery signals: stable heartbeat counter updates, temperature warnings/failures, correct setting of `ISP_ABORT_NEEDED`, `ISP_QUIESCE_NEEDED`, `FCOE_CTX_RESET_NEEDED`, or `ISP_UNRECOVERABLE`.
- Interrupt signals: valid legacy interrupt pointer bits and function ID, mailbox completions, async events, and response queue processing without spurious interrupt logs.
