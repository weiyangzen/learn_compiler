# Research: sources/linux/drivers/scsi/myrs.c

## Purpose
`myrs.c` is the Linux SCSI driver implementation for Mylex DAC960/AcceleRAID/eXtremeRAID controllers that expose the newer DAC960 V2 SCSI-based firmware interface. It registers a PCI driver, initializes controller-specific mailbox hardware, maps firmware logical and physical devices into the SCSI midlayer, exposes RAID/sysfs attributes, handles SCSI command submission and completion, and runs periodic controller monitoring.

## Important APIs/data structures
- SCSI host integration:
  - `myrs_template`
  - `myrs_queuecommand()`
  - `myrs_host_reset()`
  - `myrs_sdev_init()`
  - `myrs_sdev_configure()`
  - `myrs_sdev_destroy()`
- PCI/module integration:
  - `myrs_id_table`
  - `myrs_pci_driver`
  - `myrs_probe()`
  - `myrs_remove()`
  - `myrs_init_module()`
  - `myrs_cleanup_module()`
- Command helpers:
  - `myrs_reset_cmd()`
  - `myrs_qcmd()`
  - `myrs_exec_cmd()`
  - `myrs_get_ctlr_info()`
  - `myrs_get_ldev_info()`
  - `myrs_get_pdev_info()`
  - `myrs_dev_op()`
  - `myrs_translate_pdev()`
  - `myrs_get_event()`
  - `myrs_get_fwstatus()`
- Controller setup and resources:
  - `myrs_alloc_host()`
  - `myrs_detect()`
  - `myrs_enable_mmio_mbox()`
  - `myrs_get_config()`
  - `myrs_create_mempools()`
  - `myrs_destroy_mempools()`
  - `myrs_unmap()`
  - `myrs_cleanup()`
- Runtime monitoring and completions:
  - `myrs_monitor()`
  - `myrs_log_event()`
  - `myrs_handle_cmdblk()`
  - `myrs_handle_scsi()`
- Sysfs and RAID class:
  - SCSI device attributes: `raid_state`, `raid_level`, `rebuild`, `consistency_check`
  - SCSI host attributes: `serial`, `ctlr_num`, `processor`, `model`, `ctlr_type`, `cache_size`, `firmware`, `discovery`, `flush_cache`, `disable_enclosure_messages`
  - RAID template callbacks: `myrs_is_raid()`, `myrs_get_resync()`, `myrs_get_state()`
- Hardware variants:
  - GEM, BA, and LP init paths, mailbox operations, IRQ handlers, and `struct myrs_privdata` instances.

## Control flow
- Module load attaches a RAID class template with `raid_class_attach()` and registers `myrs_pci_driver`.
- PCI probe calls `myrs_detect()`, which allocates a SCSI host, enables the PCI device, maps BAR0 into `mmio_base`/`io_base`, runs the hardware-specific `hw_init`, and requests a shared IRQ.
- Hardware init disables interrupts, waits for firmware initialization to finish, reads fatal BIOS/error-status messages, enables the memory mailbox interface through `MYRS_IOCTL_SET_MEM_MBOX`, installs mailbox callback hooks, and enables interrupts.
- `myrs_get_config()` reads controller information, validates firmware version, sets SCSI host channel/target/queue/scatter-gather limits, and logs controller configuration.
- Probe then creates DMA pools and an ordered workqueue, starts monitor work, calls `scsi_add_host()`, and scans the host.
- SCSI discovery initializes each device:
  - Channels below `physchan_present` are physical devices; the driver reads `struct myrs_pdev_info`, stores it in `sdev->hostdata`, suppresses upper-layer attach, and allows passthrough.
  - Higher channels are logical RAID devices; the driver translates channel/id to logical-device number, reads `struct myrs_ldev_info`, stores it in `sdev->hostdata`, and publishes RAID level/state through the RAID class.
- `myrs_queuecommand()` handles a few commands locally (`REPORT_LUNS`, logical-device `MODE_SENSE`), then builds either a SCSI-10 mailbox or a SCSI-255/256 mailbox, allocates sense/DCDB/SG DMA resources as needed, maps the SCSI buffer, queues the command under `queue_lock`, and rings the memory mailbox doorbell.
- IRQ handlers for GEM, BA, and LP acknowledge interrupts, walk the status mailbox ring, map completion IDs to direct command blocks, monitor command blocks, or tagged SCSI commands, copy status/sense/residual values, clear status entries, and complete or finish commands.
- `myrs_monitor()` periodically reads health status, refreshes controller info when needed, drains controller events, updates logical-device progress/state while long operations run, and chooses primary or secondary polling intervals.
- Removal flushes cache, stops monitor resources and DMA pools, frees mailbox/DMA memory, disables interrupts, unmaps registers, frees IRQ, disables PCI, and drops the SCSI host.

## Dependencies
- Kernel PCI, interrupt, MMIO, DMA mapping, DMA pool, workqueue, mutex, spinlock, module, and delay APIs.
- SCSI midlayer APIs for host allocation, command queueing, tagged command lookup, device discovery/configuration, sense handling, DMA mapping, and scan/removal.
- RAID class APIs for exposing logical RAID state and rebuild progress.
- Firmware ABI definitions and register maps from `myrs.h`.
- Block request fields through `scsi_cmd_to_rq()` for tags, timeouts, and FUA command flags.

## Integration points
- PCI device matching uses Mylex DAC960 GEM, BA, and LP IDs and attaches family-specific `struct myrs_privdata`.
- SCSI midlayer integration is via `struct scsi_host_template`, per-command private storage sized as `struct myrs_cmdblk`, and per-device `hostdata` carrying logical or physical firmware info.
- RAID class integration reports whether a SCSI device is a RAID volume, current RAID state, and resync progress.
- Sysfs attributes allow userspace to inspect controller metadata, inspect/set device state, initiate discovery, flush cache, start/stop rebuilds, and start/stop consistency checks.
- Firmware monitoring converts controller event records into kernel log messages and updates cached physical/logical state used by sysfs and RAID class callbacks.

## Risks
- Mailbox ordering and memory barriers in the hardware-specific `write_cmd_mbox()` routines are required so firmware does not observe a partially written command.
- Direct and monitor command blocks are shared singleton resources protected by `dcmd_mutex` and fixed tags; new direct command paths must preserve serialization and tag reservations.
- IRQ handlers complete commands while holding `queue_lock`, so completion paths must remain bounded and must not introduce lock inversions.
- DMA resource handling in `myrs_queuecommand()` has multiple allocation branches; missed cleanup would leak pools or leave stale command block pointers.
- `myrs_cleanup()` calls `cs->disable_intr(cs)` even though `disable_intr` is declared to take a MMIO base pointer in `myrs.h`; this source should be checked carefully when building because the function-pointer signature and call shape are inconsistent in the listed files.
- `disable_enclosure_messages_store()` treats the sysfs `dev` as a SCSI device even though the attribute is registered in the SCSI host group, which is a potential type-conversion bug.
- Firmware ABI values are trusted for queue depth, target counts, and long-operation progress; defensive bounds and division checks matter for unusual or corrupt firmware replies.
- The driver logs physical events using `sdev_printk()` even when `scsi_device_lookup()` returns `NULL`, so null-device handling should be reviewed if event streams can reference absent devices.

## Test/build signals
- Build signals:
  - `myrs.c` must compile with `myrs.h`, SCSI host APIs, RAID class, PCI IDs, and DMA helpers.
  - Function-pointer type mismatches around interrupt disable/reset callbacks are high-value compiler warning/error signals.
- Module lifecycle signals:
  - `module_init(myrs_init_module)` attaches RAID class and registers PCI driver.
  - `module_exit(myrs_cleanup_module)` unregisters PCI and releases the RAID class template.
- Probe/runtime signals:
  - Successful probe logs controller model, firmware, channels, memory size, queue depth, max sectors, and scatter/gather limit.
  - `scsi_scan_host()` should discover logical devices on virtual channels and physical devices on physical channels.
- I/O signals:
  - Tagged SCSI commands should complete from status mailbox IDs `tag + 3`.
  - Direct command tag `1` and monitor command tag `2` should complete via `myrs_exec_cmd()`.
  - Sense data is copied only for `MYRS_STATUS_FAILED` completions with nonzero sense length.
- Sysfs signals:
  - Device attributes report RAID state/level and rebuild/consistency progress.
  - Host attributes report serial/model/cache/firmware and can trigger discovery or cache flush.
