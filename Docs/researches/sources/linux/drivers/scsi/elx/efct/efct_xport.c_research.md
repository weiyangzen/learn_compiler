# Research: sources/linux/drivers/scsi/elx/efct/efct_xport.c

## Purpose

`efct_xport.c` implements the EFCT transport-facing lifecycle and FC transport registration. It attaches hardware and IO pools, initializes target and SCSI host state, manages debugfs and periodic stats, exposes xport status/control operations, registers FC transport templates, creates/removes SCSI hosts and NPIV vports, and fills FC host attributes/statistics.

## Important APIs/Data Structures

- `efct_xport_alloc()`, `efct_xport_attach()`, `efct_xport_initialize()`, `efct_xport_detach()`, `efct_xport_free()`: xport lifecycle.
- `efct_xport_status()`: returns configured port state, live port state, link speed, cached stats, or resets link/host stats.
- `efct_xport_control()`: handles port online/offline/shutdown and requested WWNN/WWPN settings.
- FC transport registration: `efct_scsi_reg_fc_transport()`, `efct_scsi_release_fc_transport()`, `efct_attach_fc_transport()`, `efct_attach_vport_fc_transport()`, `efct_release_fc_transport()`.
- SCSI host lifecycle: `efct_scsi_new_device()`, `efct_scsi_del_device()`, `efct_scsi_new_vport()`, `efct_scsi_del_vport()`.
- FC attribute callbacks: host port ID/type/state/speed/fabric name, stats, stats reset, issue LIP, vport create/delete/disable.
- Static objects: `efct_template`, `efct_xport_functions`, `efct_vport_functions`, transport template pointers, debugfs root/count.

## Control Flow

Attach begins with `efct_xport_alloc()` and `efct_xport_attach()`. Attach calls `efct_hw_setup()`, parses the configured RQ filter, and creates the software IO pool sized by hardware SGL capacity. Full initialization then initializes pending IO counters/lists, calls `efct_hw_init()`, initializes target device state with `efct_scsi_tgt_new_device()`, creates the SCSI host with `efct_scsi_new_device()`, starts periodic stats collection, and creates debugfs session directories.

Stats collection uses `efct_xport_config_stats_timer()` to issue async link and host stats mailbox commands every three seconds and cache results in `xport->fc_xport_stats`. Synchronous reset in `efct_xport_status(EFCT_XPORT_LINK_STAT_RESET)` issues clear commands and waits on completions.

Control operations route online/offline to `efct_hw_port_control()` and shutdown to link down plus EFC domain teardown waiting. Shutdown handles reset-required cases by forcing domain lost, waits for domain-free completion, unregisters the callback, and deletes saved virtual ports.

SCSI host creation allocates a `Scsi_Host` with `struct efct_vport` hostdata, sets queue/lun/SGL limits, attaches an FC transport template, calls `scsi_add_host_with_dma()`, fills symbolic name, supported classes/speeds, node/port names, and NPIV capacity. Vport creation follows the same host setup for a child `fc_vport` and stores the resulting `struct efct_vport` in `fc_vport->dd_data`.

## Dependencies

This file depends on hardware APIs from `efct_hw.c`, IO pool APIs from `efct_io.c`, target lifecycle from `efct_lio.c`, FC transport APIs from the SCSI FC transport core, SCSI host allocation/removal APIs, debugfs, timers, completions, EFC domain/vport helpers, and SLI link-module capability queries.

## Integration Points

- Driver probe/remove paths are expected to call this file for xport attach/initialize/control/detach/free.
- `efct_lio.c` calls `efct_xport_control()` when configfs enables/disables TPGs.
- `efct_scsi.c` uses `xport->io_pending_list` and counters initialized here.
- FC transport core calls the static function templates for sysfs attributes, stats, LIP, and NPIV vport operations.
- `efct_hw.c` supplies link speed and stats that this file translates to FC host attributes.

## Risks

- `efct_xport_init_debugfs()` uses a shared root/count; detach ordering must match attach to avoid removing the root while another device uses it.
- Stats timer callbacks issue async mailbox commands; detach must delete the timer and ensure hardware teardown does not race completions.
- Error paths in SCSI host/vport creation should release partially allocated hosts if `scsi_add_host_with_dma()` fails.
- Shutdown waits for domain free with a timeout; failure triggers a warning and can leave discovery/session state inconsistent.
- Vport `dd_fcvport_size` is hard-coded as 128 with a comment noting it should be a real structure size.

## Test/Build Signals

Build should include SCSI FC transport and target mode support. Runtime signals include successful FC transport attach/release, SCSI host registration, FC host sysfs attributes, stats updates and reset, port online/offline, issue-LIP behavior, NPIV vport create/delete, debugfs cleanup, and clean xport detach with hardware teardown.
