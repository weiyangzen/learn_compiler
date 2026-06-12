# Research: sources/linux/drivers/ata/libata-core.c

## Purpose

`libata-core.c` is the central coordination layer for the Linux libata subsystem. It provides shared ATA/SATA helper logic for low-level host controller drivers, covering device/link iteration, device identification and capability parsing, transfer-mode negotiation, internal command execution, queued-command lifecycle management, host/port allocation and registration, power-management hooks, transport integration, and module-level policy knobs. The file acts as the glue between hardware-specific `ata_port_operations`, libata error handling, the SCSI midlayer, SATA transport helpers, ACPI/PM support, and optional PCI/platform bus integration.

## Important APIs And Data Structures

Primary exported helpers and their roles:

- `ata_link_next()` and `ata_dev_next()` iterate links/devices across host, PMP, and slave-link topologies.
- `ata_exec_internal()` issues synchronous internal ATA/ATAPI commands using the reserved internal tag and waits for completion.
- `ata_id_xfermask()`, `ata_pack_xfermask()`, `ata_unpack_xfermask()`, `ata_xfer_mode2mask()`, and related helpers derive transfer capabilities from IDENTIFY data and map them into libata bitmasks/modes.
- `ata_dev_configure()` interprets IDENTIFY data, applies quirks, initializes geometry/capabilities, and enables optional features such as LPM, FUA, sense reporting, ZAC, trusted computing, CPR, and CDL.
- `ata_set_mode()` and `ata_dev_set_mode()` compute, program, and validate PIO/MWDMA/UDMA timings and `SET FEATURES - XFER` state.
- `ata_qc_issue()`, `ata_qc_complete()`, `__ata_qc_complete()`, and `ata_qc_get_active()` own queued-command activation, DMA mapping, completion, EH escalation, and active-tag bookkeeping.
- `ata_wait_ready()`, `ata_wait_after_reset()`, `ata_std_prereset()`, and `ata_std_postreset()` implement common reset/readiness sequencing for error handling.
- `ata_port_alloc()`, `ata_host_alloc()`, `ata_host_start()`, `ata_host_register()`, and `ata_host_activate()` build the host/port object graph, finalize ops inheritance, start ports, bind IRQs, register SCSI/transport objects, and trigger asynchronous probing.
- `ata_host_detach()`, `ata_pci_remove_one()`, and `ata_platform_remove_one()` unwind live ports and attached devices during removal.
- `ata_msleep()` and `ata_wait_register()` are EH-aware wait primitives used throughout probing and recovery paths.

Key data structures visible in this file:

- `struct ata_host`: host-wide state including lock, EH mutex/ownership, ops, device pointer, and port array.
- `struct ata_port`: per-port state including flags, cable type, work items, transport/SCSI association, active-QC state, and ops.
- `struct ata_link`: topology node for host/slave/PMP links with EH context/info, speed limits, active tag state, and device array.
- `struct ata_device`: per-device identity, quirks, feature flags, geometry, transfer masks/modes, power state, and SCSI binding.
- `struct ata_queued_cmd`: in-flight command descriptor holding taskfile, DMA/scatterlist state, completion callback, tag, error mask, and result taskfile.
- `struct ata_port_operations`: low-level driver callback table. `ata_finalize_port_ops()` resolves inheritance chains into direct function pointers.
- `struct ata_force_param` and `struct ata_force_ent` (under `CONFIG_ATA_FORCE`): parsed kernel-command-line overrides for cable, speed, xfer mode, quirks, and flags.

Module/global policy inputs:

- Module params such as `atapi_enabled`, `atapi_dmadir`, `libata_fua`, `libata_dma_mask`, `ata_probe_timeout`, `libata_noacpi`, `libata_allow_tpm`, and `atapi_an` alter probing and feature policy globally.
- `ata_base_port_ops` and `ata_dummy_port_ops` provide baseline/reset-only or no-op operation tables for drivers to inherit from.

## Control Flow

High-level initialization path:

1. Module init (`ata_init()`) parses `libata.force`, initializes the SFF layer via `ata_sff_init()`, and brings up transport support with `libata_transport_init()`.
2. A low-level driver allocates a host with `ata_host_alloc()` or `ata_host_alloc_pinfo()`, which allocates ports through `ata_port_alloc()` and initializes root links/devices through `ata_link_init()` and `ata_dev_init()`.
3. `ata_host_start()` finalizes inherited port ops, calls per-port `port_start()`, and freezes ports for controlled probing.
4. `ata_host_register()` creates transport objects, registers SCSI hosts, initializes cable/speed state, logs per-port capabilities, and schedules `async_port_probe()` for each port.
5. `async_port_probe()` triggers `ata_port_probe()`, which requests EH-driven reset/probe work; after EH completes, SCSI scanning is launched.

Device discovery and configuration path:

1. EH/probe logic obtains IDENTIFY data using helpers such as `ata_do_dev_read_id()` / `ata_dev_read_id()`.
2. `ata_dev_configure()` clears cached logs, applies static and forced quirks, rejects unsupported devices/classes, applies ACPI and HPA adjustments, parses IDENTIFY fields, sets capacity/geometry, configures optional features, and computes `max_sectors`.
3. `ata_set_mode()` calculates each enabled device’s transfer masks, applies cable and policy limits, programs host-side PIO/DMA timings via `set_piomode()` / `set_dmamode()`, and calls `ata_dev_set_mode()` to issue `SET FEATURES - XFER` and revalidate the device.

Queued command path:

1. `ata_qc_issue()` validates tags and topology state, marks the link/port active, checks adapter accessibility, prepares DMA mappings/scatterlists if needed, optionally aborts sleeping devices into EH reset, then calls LLD hooks `qc_prep()` and `qc_issue()`.
2. On successful interrupt/completion, `ata_qc_complete()` handles internal commands directly, escalates failures to EH, reads result taskfile if requested, triggers post-success actions such as revalidation for feature-changing commands, and then delegates final teardown to `__ata_qc_complete()`.
3. `__ata_qc_complete()` unmaps DMA, clears active tags/sactive bits and exclusive ownership, marks the QC inactive, updates `ap->qc_active`, and invokes the command-specific completion callback.

Internal command path:

1. `ata_exec_internal()` reserves the internal QC slot, snapshots and clears link/port active state, prepares taskfile/CDB/data buffer state, and issues the command through `ata_qc_issue()`.
2. It releases EH ownership while waiting, enforces command-specific or probe-specific timeouts, freezes the port on timeout races, runs optional `post_internal_cmd()`, derives minimal error classification, restores preempted active state, and returns an `AC_ERR_*` mask.

Reset/readiness path:

- `ata_std_prereset()` resumes SATA PHYs when needed and suppresses softreset on offline links.
- `ata_wait_ready()` repeatedly polls a readiness callback with special handling for transient `-ENODEV`, SATA 0xff status behavior, and long-responding links.
- `ata_wait_after_reset()` inserts the standard post-reset delay before deferring to `ata_wait_ready()`.
- `ata_std_postreset()` clears SATA SError and prints link state.

Power-management and removal path:

- PM callbacks route suspend/resume requests through EH using `ata_port_request_pm()`, `ata_port_suspend()`, and `ata_port_resume()`, with runtime-idle suppression for non-ZPODD ATAPI optical devices.
- Detach flows (`ata_port_detach()`, `ata_host_detach()`) synchronize outstanding async probe/EH work, remove SCSI devices, mark ports unloading, cancel work items, delete transport objects, and remove the SCSI host.

## Dependencies

Internal libata dependencies:

- Public and private libata headers: `<linux/libata.h>`, `"libata.h"`, and `"libata-transport.h"`.
- SFF helper layer and transport layer initialization/teardown via `ata_sff_init()`, `ata_sff_exit()`, `ata_sff_flush_pio_task()`, and `libata_transport_init()/exit()`.
- Error-handling helpers such as `ata_port_schedule_eh()`, `ata_port_wait_eh()`, `ata_eh_freeze_port()`, `ata_eh_acquire()`, `ata_eh_release()`, `ata_qc_schedule_eh()`, and EH info/context structures.
- SATA-specific helpers including `sata_scr_read()`, `sata_scr_write()`, `sata_link_resume()`, `sata_spd_string()`, and PMP-related topology handling.
- ACPI/device-feature helpers such as `ata_acpi_on_devcfg()`, `ata_acpi_port_power_on()`, `ata_acpi_dissociate()`, `ata_clear_log_directory()`, `zpodd_*()`, and CDL resource helpers.

Kernel subsystem dependencies:

- SCSI midlayer: `scsi_host_put()`, `scsi_remove_device()`, `scsi_remove_host()`, `ata_scsi_add_hosts()`, `ata_scsi_scan_host()`, and `struct scsi_host_template`.
- Workqueue, async, completion, timer, PM runtime, PCI, platform-device, LED trigger, ratelimit, and devres infrastructure.
- Tracepoints from `trace/events/libata.h` are emitted for QC prep/issue/completion paths.

Conditional dependencies:

- `CONFIG_PM` gates ATA port device PM ops and PCI PM helpers.
- `CONFIG_PCI` adds PCI removal/shutdown/suspend/resume helpers.
- `CONFIG_ATA_FORCE` adds kernel-parameter parsing for forced settings.
- `CONFIG_ATA_ACPI` enables ACPI timing/filter helpers and `ata_timing_cycle2mode()`.

## Integration Points

- Low-level ATA drivers integrate primarily by supplying `struct ata_port_operations` implementations for callbacks such as `port_start`, `port_stop`, `qc_prep`, `qc_issue`, `qc_fill_rtf`, `set_piomode`, `set_dmamode`, and optional PM/internal-command hooks.
- The SCSI layer is the upper-layer consumer: libata ports are exposed as SCSI hosts, ATA/ATAPI devices are surfaced as SCSI devices, and command completion/error escalation ultimately feeds the SCSI request/EH model.
- SATA transport and sysfs integration occurs through `ata_tport_add/delete()` and `ata_tlink_delete()`.
- Bus glue integrates through `ata_host_activate()` for common host bring-up and through PCI/platform remove/shutdown/suspend/resume wrappers.
- Runtime policy can be changed globally through module parameters and boot-time `libata.force` parsing, which directly influences cable reporting, speed limits, transfer modes, and device quirks.

## Risks

- Concurrency is intricate. Active-tag state (`active_tag`, `sactive`, `qc_active`, `nr_active_links`) is manipulated under host locks and in parallel with interrupts and EH; mistakes here can produce double completion, stale activity accounting, or missed recovery.
- `ata_exec_internal()` temporarily clears live activity state to run internal commands. Any caller assumptions about concurrent command visibility would be fragile, and timeout races explicitly rely on port freezing to avoid duplicate completion.
- Transfer-mode negotiation is failure-prone around broken legacy devices, cable misdetection, bridges, and quirks. The code includes many exception paths (`NOSETXFER`, CFA, 40-wire limits, bridge “knobble” behavior), which implies high regression risk for seemingly small logic changes.
- Device-configuration behavior is heavily policy- and quirk-driven. Global module params and `libata.force` overrides can bypass normal detection, so behavior in the field may diverge sharply from default code paths.
- Probe, EH, PM, and detach sequencing are tightly coupled. Incorrect ordering can deadlock with EH ownership, race with async probe/scsi rescan work, or remove devices while work items remain pending.
- The file mixes generic libata logic with bus-specific and PM-specific helpers. Refactors that assume a single lifecycle can easily break PCI, platform, SAS, or runtime-PM specific paths.

## Test/Build Signals

- The file is part of the `drivers/ata` core and is intended to be built as the libata library module/core for Linux ATA drivers.
- In-file comments point maintainers to generated libata documentation via `make {ps|pdf}docs` and `Documentation/driver-api/libata.rst`, which is a documentation signal rather than a runtime test.
- Build/configuration coverage is fragmented by `CONFIG_PM`, `CONFIG_PCI`, `CONFIG_ATA_FORCE`, and `CONFIG_ATA_ACPI`; meaningful validation requires compiling multiple kernel configuration combinations, not just a single default config.
- Runtime validation signals are primarily dmesg/trace based: link-status logs, device capability prints, transfer-mode configuration messages, timeout/failure warnings, and exported libata tracepoints.
- Because this file exports many core symbols used by low-level drivers, integration confidence depends on exercising host activation, probe, reset/EH, DMA and PIO I/O, suspend/resume, and detach paths on both SATA and legacy/PATA-style topologies.
