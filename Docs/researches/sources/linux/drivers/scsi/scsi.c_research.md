# Research: sources/linux/drivers/scsi/scsi.c

## Purpose

This file implements central SCSI midlayer services: command completion handoff, queue depth management, Vital Product Data retrieval and caching, command support probing, Command Duration Limits handling, SCSI device reference/lookup iteration helpers, logging hooks, and SCSI core subsystem initialization and shutdown.

## Important APIs/Data Structures

- `scsi_finish_command()`: marks a command/device unbusy, clears blocked counters, lets the upper SCSI driver compute completed bytes, and calls `scsi_io_completion()`.
- `scsi_change_queue_depth()` and `scsi_track_queue_full()`: adjust per-device queue depth and react to repeated QUEUE_FULL events.
- `scsi_vpd_inquiry()`, `scsi_get_vpd_size()`, `scsi_get_vpd_page()`, `scsi_get_vpd_buf()`, `scsi_update_vpd_page()`, and `scsi_attach_vpd()`: retrieve and cache VPD pages.
- `scsi_report_opcode()`: uses REPORT SUPPORTED OPERATION CODES to determine command support.
- `scsi_cdl_check()` and `scsi_cdl_enable()`: detect and enable/disable Command Duration Limits support.
- `scsi_device_get()` and `scsi_device_put()`: combine device references with low-level driver module references.
- Iteration/lookup helpers: `__scsi_iterate_devices()`, `starget_for_each_device()`, `__starget_for_each_device()`, `__scsi_device_lookup_by_target()`, `scsi_device_lookup_by_target()`, `__scsi_device_lookup()`, and `scsi_device_lookup()`.
- Logging functions under `CONFIG_SCSI_LOGGING`: `scsi_log_send()` and `scsi_log_completion()`.
- Module parameter `scsi_logging_level`.

## Control Flow

Command completion flows through `scsi_finish_command()`: it clears busy/block state, logs if enabled, computes good bytes from the SCSI driver callback or residual, and hands the command to the block/SCSI I/O completion path.

VPD retrieval first checks support, probes supported pages and page size with small inquiries, then retrieves a bounded full page. `scsi_attach_vpd()` retrieves page 0 and selectively caches known pages using RCU replacement under the inquiry mutex.

Opcode and CDL probing issue SCSI commands with bounded buffers and sense handling. CDL support updates read/write command selection and, for ATA devices, may use MODE SENSE/SELECT to synchronize enable state.

Device iteration and lookup helpers take host locks where needed, skip deleted/pseudo devices, and acquire references for public variants. Subsystem initialization calls procfs, device info, host, sysctl, sysfs, and netlink setup in order; failures unwind in reverse order.

## Dependencies

The file depends on the SCSI midlayer headers, block request helpers, module/reference APIs, proc/sysfs/sysctl/netlink initialization helpers declared elsewhere, RCU, mutexes, unaligned access helpers, logging and trace infrastructure, and SCSI command execution helpers.

## Integration Points

- Upper SCSI device drivers integrate through `struct scsi_driver->done`.
- Low-level drivers and other kernel code use exported queue depth, VPD, opcode, reference, iteration, and lookup helpers.
- The block layer is involved through request passthrough checks, queue depth updates, and I/O completion.
- Device model integration occurs through `get_device()`, `put_device()`, SCSI device generic devices, and target/host lists.
- Module initialization registers the SCSI subsystem early through `subsys_initcall(init_scsi)`.

## Risks

- Queue-depth changes depend on `budget_map` existing; callers must handle `-EINVAL` or no-op behavior.
- VPD probing has many legacy-device guardrails, but malformed devices can still return inconsistent lengths and require truncation/retry logic.
- RCU-managed VPD pointers require readers to follow the expected synchronization rules outside this file.
- `scsi_device_get()` must be called with a valid lifetime guarantee or host lock as documented.
- Public lookup helpers skip deleted devices, but unlocked variants require strict host-lock discipline from callers.
- CDL enablement for ATA devices modifies mode pages and must avoid unnecessary toggles because enabling can reset device statistics.

## Test/Build Signals

- Build signals include exported symbols resolving for drivers and successful SCSI core subsystem initialization.
- Runtime initialization should log `SCSI subsystem initialized`; failures log cleanup with the negative error.
- VPD tests should cover unsupported VPD, long page 0, short headers, changing page sizes, and RCU replacement.
- Queue tests should cover queue depth resize, repeated QUEUE_FULL handling, and budget map absence.
- Device lifetime tests should validate reference acquisition/release under deletion, cancellation, and module unload conditions.
