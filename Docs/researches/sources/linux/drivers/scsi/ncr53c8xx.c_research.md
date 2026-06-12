# Research: sources/linux/drivers/scsi/ncr53c8xx.c

## Purpose

`ncr53c8xx.c` is the host-side implementation of the Linux NCR/Symbios 53C8xx SCSI driver variant that now targets the 53C720-style core. It connects the Linux SCSI midlayer to a SCRIPTS-driven PCI SCSI controller by allocating DMA-visible command/control blocks, building SCSI message and scatter/gather descriptors, binding SCRIPTS programs to bus addresses, starting the chip, handling interrupts and timeouts, and translating controller/SCSI statuses back into `struct scsi_cmnd` completions.

The file is both a Linux driver adapter and a firmware/program loader for the NCR SCRIPTS engine. Its central invariant is that the CPU-owned `ncb`, `tcb`, `lcb`, and `ccb` structures must remain coherent with the DMA/SCRIPTS-visible data blocks that the chip follows during selection, reselection, data movement, negotiation, completion, and error recovery.

## Important APIs/Data Structures

- `struct ncb` is the per-controller state block. It stores the global SCRIPTS header, Linux completion/waiting lists, spinlock, saved and runtime register values, target table, MMIO register mapping, SCRIPTS memory pointers and bus addresses, queue/timer state, chip feature limits, message buffers, and release synchronization.
- `struct tcb` is per target. It contains reselection jump links, SCRIPTS snippets for loading synchronous/wide transfer registers, LUN jump links, negotiation state, transfer counters, user limits, and the associated `struct scsi_target`.
- `struct lcb` is per target/LUN. It owns free/busy/wait/skip CCB queues, queue depth and tag accounting, the reselection tag jump table, queue-full backoff state, and held/skipped CCB tracking.
- `struct ccb` is per SCSI command nexus. It begins with `struct dsb`, the DMA-visible header and SCRIPTS tables, then launch/restart mini-scripts, phase-mismatch patch space, copied CDB and sense buffers, outgoing message buffers, tag/target/LUN metadata, and list links.
- `struct script` and `struct scripth` describe the layout of the generated NCR SCRIPTS programs. `script` may be loaded into on-chip RAM; `scripth` remains in host memory. Their field sizes are part of the ABI with `script0`/`scripth0` initializers and relocation code.
- `struct host_data` stores the driver's `struct ncb *` in `Scsi_Host.hostdata`.
- `struct ncr_cmd_priv` is used through `scsi_cmd_priv(cmd)` to track whether command data was DMA-mapped.
- Main Linux-facing APIs are `ncr_attach()`, `ncr53c8xx_release()`, `ncr53c8xx_intr()`, `ncr53c8xx_init()`, `ncr53c8xx_exit()`, plus the SCSI template callbacks installed by `ncr_attach()`: `queuecommand`, `sdev_init`, `sdev_configure`, and `eh_bus_reset_handler`.
- Key internal APIs include `ncr_queue_command()`, `ncr_get_ccb()`, `ncr_free_ccb()`, `ncr_complete()`, `ncr_exception()`, `ncr_int_sir()`, `ncr_int_ma()`, `ncr_reset_bus()`, `ncr_timeout()`, `ncr_script_copy_and_bind()`, and `ncr_scatter()`.

## Control Flow

Attach begins in `ncr_attach()`. The function fills the caller's `scsi_host_template`, allocates a `Scsi_Host`, allocates DMA-visible `ncb`, default `ccb`, `script0`, and `scripth0`, maps the controller registers, derives feature-dependent register settings in `ncr_prepare_setting()`, configures host limits, fills and relocates `script0`/`scripth0`, initializes reselection jump chains and the default CCB, runs `ncr_snooptest()`, resets the SCSI bus, handles any reset exception, enables disconnection, and starts the periodic timeout routine through `ncr_timeout()`.

Command submission enters through `ncr53c8xx_queue_command_lck()`. It initializes per-command private mapping state, locks `np->smp_lock`, calls `ncr_queue_command()`, and either leaves a queued command for hardware execution or completes rejected commands immediately after unlocking. `ncr_queue_command()` validates target/LUN, respects reset settle time, obtains a CCB, builds IDENTIFY/tag/negotiation messages, maps scatter/gather entries with `ncr_scatter()`, chooses SCRIPTS data pointers for data-in/data-out/no-data/bidirectional commands, populates CCB fields, marks the command busy, and places the launch script into the SCRIPTS start queue via `ncr_start_next_ccb()` or `ncr_put_start_queue()`.

The chip consumes the start queue and executes SCRIPTS. Completion is signaled by SCRIPTS state changes and interrupts. `ncr53c8xx_intr()` locks the controller, calls `ncr_exception()`, extracts `np->done_list`, unlocks, and invokes `scsi_done()` callbacks through `ncr_flush_done_cmds()`. This split avoids calling the SCSI midlayer while holding the driver lock.

`ncr_exception()` first handles on-the-fly completion interrupts and then decodes SCSI (`SIST`) and DMA/SCRIPTS (`DSTAT`) interrupt causes. Fast paths dispatch SCSI bus mode changes, parity errors, phase mismatches, and programmed SCRIPTS interrupts. Hard errors log registers, clear FIFOs, and may reset the bus. Selection timeout, unexpected disconnect, and reset have dedicated paths.

Programmed SCRIPTS interrupts are processed by `ncr_int_sir()`. It handles reselection errors, done queue overflow, bad status redo logic, transfer negotiation success/failure, reject handling, ignored residue, and protocol anomalies. `ncr_sir_to_redo()` requeues commands for QUEUE FULL or auto-sense after CHECK CONDITION/COMMAND TERMINATED.

Completion runs through `ncr_wakeup_done()` and `ncr_complete()`. `ncr_complete()` translates host/SCSI status into `cmd->result`, copies auto-sense data when needed, updates per-target counters and queue-full tag recovery, frees the CCB/tag, restarts pending LUN/controller waiting work, and appends the command to `np->done_list`.

Teardown runs through `ncr53c8xx_release()` and `ncr_detach()`. The driver stops the timer path using `release_stage`, disables chip interrupts, resets the chip, restores saved register settings, frees dynamically allocated CCBs, LCBs, SCRIPTS buffers, the default CCB, and the NCB, then drops the SCSI host reference.

## Dependencies

- Linux block/SCSI midlayer headers provide `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, queue depth helpers, sense buffers, status setters, and the `DEF_SCSI_QCMD` wrapper.
- SPI transport support is used for target negotiation and sysfs-visible settings: `spi_attach_transport()`, `spi_release_transport()`, `spi_support_sync()`, `spi_support_wide()`, `spi_populate_sync_msg()`, `spi_populate_width_msg()`, `spi_dv_device()`, and `spi_signalling()`.
- DMA mapping helpers in this file depend on Linux DMA APIs and `struct scatterlist`; SCRIPTS-visible allocations use the file's pool allocator and virtual-to-bus tracking wrappers such as `m_calloc_dma()`, `__m_calloc_dma()`, `vtobus()`, `map_scsi_sg_data()`, and `unmap_scsi_data()`.
- Register access, endian conversion, feature flags, SCRIPTS opcode macros, setup defaults, and device descriptors come from `ncr53c8xx.h`.
- Timing and concurrency rely on `jiffies`, `HZ`, `timer_list`, `udelay()`, `mdelay()`, `spin_lock_irqsave()`, memory barriers, and interrupt registration by the bus-specific caller around this shared core.

## Integration Points

- Bus/probe code supplies `struct ncr_device` and invokes `ncr_attach()` with a SCSI host template. The file does not discover PCI devices itself; the history comment notes a "PCI-ectomy" and points discovery at other drivers.
- The Linux SCSI midlayer calls the installed queue, device init/configure, and bus reset callbacks. The driver returns completions through `scsi_done()` after commands are unmapped.
- The SPI transport template exposes period, offset, width, and signalling hooks. User changes to period/offset/width update `tcb` limits and force renegotiation through `ncr_negotiate()`.
- The sysfs host attribute group exposes the chip revision through `revision`.
- Module/boot setup uses the `ncr53c8xx` parameter or `__setup("ncr53c8xx=", ...)`, delegated to `sym53c8xx__setup()`.
- Hardware integration is direct MMIO through `np->reg` and the `INB/OUTB/OUTL_DSP` macro family supplied by the header.

## Risks

- The code depends on exact structure offsets, endian-specific byte ordering, cache-line/DMA visibility, and SCRIPTS field lengths. A small layout or size change can break hardware execution rather than failing at compile time.
- `ncr_script_copy_and_bind()` panics on unexpected relocation tags and warns on zero opcodes, so script table edits require synchronized updates to `struct script`, `struct scripth`, and relocation markers.
- The DMA pool and `vtobus()` model is old and assumes allocations remain addressable in the way the chip expects. Any architecture/IOMMU change around DMA addressing can expose cache coherency or address truncation bugs.
- Interrupt paths handle posted PCI writes, prefetch, FIFO state, and phase mismatch recovery. Missing a barrier or register flush can cause lost completions or stale CCB status.
- Error recovery often resets the SCSI bus for unrecoverable states. That is conservative but disruptive to all devices on the bus.
- Queue/tag handling uses multiple counters and lists per LUN plus a controller-wide waiting list. Bugs in `busyccbs`, `queuedccbs`, `tags_umap`, or `jump_ccb` updates can deadlock commands or misroute reselections.
- Negotiation state is split among `spi_target` fields, `tcb` values, CCB messages, chip registers, and SCRIPTS-visible select tables. A failed negotiation must clear all of them consistently.
- Some paths call `BUG_ON()` if SCRIPTS-visible state is inconsistent, which makes corrupt hardware/driver state fatal.

## Test/Build Signals

- Compile coverage should include `ncr53c8xx.c` with `ncr53c8xx.h`; useful build failures would likely involve missing SCSI/SPI API changes, changed queue callback signatures, DMA mapping helper drift, or structure/constant mismatches.
- Runtime attach logs identify the controller as `ncr53c720-<unit>`, print revision/IRQ, bus speed, parity/differential mode, optional on-chip RAM, and cache-test failures. `CACHE TEST FAILED` or `script too large, NOT using on chip RAM` are direct initialization signals.
- `ncr_snooptest()` and `ncr_regtest()` are built-in hardware/cache sanity checks during attach; failure aborts attachment.
- Interrupt/runtime diagnostics include selection timeout, SCSI reset, bus mode change, parity error, phase mismatch, unexpected disconnect, queue full, negotiation messages, and hard-error register dumps depending on verbosity/debug flags.
- Functional validation would need real or emulated NCR53C720-compatible hardware because major behavior is executed by SCRIPTS on the controller, not just C code.
