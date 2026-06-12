# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_glue.c

## Purpose

`sym_glue.c` is the Linux PCI/SCSI integration layer for the Symbios/LSI 53C8xx and 53C1010 driver. It registers the PCI driver and SCSI host template, exposes module parameters, probes and removes adapters, maps device resources, bridges Linux `scsi_cmnd` requests into driver CCBs, handles SCSI error recovery entry points, and participates in PCI error recovery.

## Important APIs/Data Structures

- `sym_driver_setup` and `sym_debug_flags` hold module-level configuration and debug state. Module parameters expose queue depth, burst, LED, differential mode, IRQ mode, bus checking, host ID, verbosity, debug flags, settle delay, NVRAM behavior, exclusion list, and safe mode.
- `struct sym_ucmd` is the per-command Linux private area used mainly for error-handling completion synchronization.
- `sym_xpt_done()`, `sym_xpt_async_bus_reset()`, and `sym_set_cam_result_error()` are OS-facing completion/result functions called by hardware code.
- `sym_scatter()`, `sym_setup_cdb()`, and `sym_setup_data_and_start()` map Linux SCSI buffers into driver SGE tables, set command/data script pointers, and enqueue the CCB to the hardware start queue.
- `sym53c8xx_queue_command_lck()` is the SCSI midlayer queuecommand path.
- `sym53c8xx_intr()` and `sym53c8xx_timer()` are Linux wrappers for the hardware interrupt and periodic timer.
- Error handlers `sym53c8xx_eh_abort_handler()`, target reset, bus reset, and host reset bridge SCSI EH requests to lower-level abort/reset helpers.
- `sym2_template`, `sym2_id_table`, `sym2_err_handler`, and `sym2_driver` define SCSI, PCI ID, PCI error recovery, and module registration surfaces.

## Control Flow

Module initialization parses parameters, attaches the SPI transport template, and registers the PCI driver. Probe enables the PCI device, requests BARs, checks support and RAID ownership, maps registers/SRAM, applies workarounds, handles special PQS/PDS cards, reads NVRAM, attaches an HCB, registers a SCSI host, and starts scanning. Attach selects firmware, allocates `Scsi_Host` and HCB state, configures DMA mask, initializes hardware through `sym_hcb_attach()`, installs IRQ handling, resets the SCSI bus, starts SCRIPTS, starts the timer, and fills host limits.

Command flow enters through `queuecommand`, clears per-command private state, respects SCSI bus settle delay, allocates a CCB, builds identify/tag/negotiation state in `sym_queue_scsiio()`, maps scatter-gather data in this file, sets data script pointers, and calls `sym_put_start_queue()`. Completion flows back from `sym_hipd.c` into `sym_xpt_done()`, which completes any EH waiter, unmaps DMA, and calls `scsi_done()`.

Error flow starts from Linux EH callbacks. Abort marks or synchronizes the CCB through `sym_abort_scsiio()` and waits for completion. Target reset sends a target reset and waits for affected CCBs. Bus reset directly resets the SCSI bus. Host reset also coordinates with PCI channel recovery if the device is offline, then restarts hardware. PCI error callbacks disable or re-enable the device, request register dumps, restart function 0 after slot reset, and release blocked EH through `sym2_io_resume()`.

## Dependencies

The file depends on Linux module, PCI, interrupt, spinlock, SCSI midlayer, SCSI transport, and SPI transport APIs. It includes `sym_glue.h` for shared driver structures and `sym_nvram.h` for NVRAM setup. It calls many hardware-core functions from `sym_hipd.c`, including firmware lookup/attach/free, chip table lookup, interrupt dispatch, start/reset/abort helpers, queueing, LCB allocation/free, and register dumps.

Firmware label addresses are used indirectly through `SCRIPTA_BA()` and `SCRIPTB_BA()` when command data pointers are set to `data_in`, `data_out`, or `no_data` script fragments.

## Integration Points

The main kernel integration points are `module_init(sym2_init)`, `module_exit(sym2_exit)`, `pci_register_driver()`, `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, and the SPI transport callbacks for offset, period, width, DT, and signalling. Device lifecycle integrates with PCI resource ownership and Linux SCSI host registration. Runtime I/O integrates with the SCSI midlayer through `queuecommand`, `scsi_dma_map()`, `scsi_dma_unmap()`, `scsi_done()`, queue depth configuration, and device validation.

The lower-level hardware engine depends on this layer for Linux result encoding, DMA mapping, IRQ locking, timer scheduling, PCI bus error logging, and EH completion handshakes.

## Risks

Resource lifetime is complex because probe has several partially initialized states: register/SRAM mappings may belong to the temporary `sym_device` before attach or to the HCB after attach, and `do_iounmap`/`do_disable_device` must track ownership precisely. Error recovery paths mix spinlocks, completions, PCI offline checks, and hardware resets; races around `ucmd->eh_done` or `sym_data->io_reset` could lead to missed completions or stale pointers.

DMA and scatter-gather handling is another risk area. `sym_scatter()` rejects commands above `SYM_CONF_MAX_SG`, adjusts odd-byte lengths for wide transfers, and must always unmap on failure or completion. `sym_setup_data_and_start()` rejects bidirectional DMA by completing with error. Incorrect direction or pointer setup would send SCRIPTS into the wrong data fragment.

The `safe` and `excl` module parameter parsers are simple and old-style. The exclusion parser advances through `simple_strtoul()` without requiring separators to be valid, so malformed input can produce surprising behavior. Optional proc/user command support can change negotiation, flags, and resets at runtime under the host lock.

## Test/Build Signals

Build signals include successful compilation against the current Linux SCSI host template fields, PCI error handler APIs, SPI transport API, and DMA mapping helpers. Runtime attach signals include a detected supported PCI ID, successful BAR mapping, firmware selection, IRQ registration, SCSI bus reset, SCRIPTS startup, and host scan. Runtime I/O signals include successful queuecommand returns, done-queue completions, correct residual/result reporting, and no DMA mapping leaks. Recovery signals include abort/target/bus/host reset completion logs, PCI slot recovery callback progression, and register dumps on MMIO-enabled error recovery.
