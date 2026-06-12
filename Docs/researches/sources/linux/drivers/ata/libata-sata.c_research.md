# Research: sources/linux/drivers/ata/libata-sata.c

## Purpose
`libata-sata.c` contains SATA-specific libata helpers that sit between generic ATA core logic and SATA-aware host drivers. It provides SCR access wrappers, FIS conversion routines, link debounce/resume/reset helpers, link power management support, queue-depth and NCQ-priority sysfs controls, async notification handling, and NCQ error/sense log analysis.

## Important APIs/Data Structures
- `const unsigned int sata_deb_timing_*[]`: exported debounce timing presets used during resume and hardreset.
- `sata_scr_valid()`, `sata_scr_read()`, `sata_scr_write()`, `sata_scr_write_flush()`: exported SCR access layer. These dispatch to host-link `ap->ops->scr_*` methods or PMP-specific accessors for fan-out links.
- `ata_tf_to_fis()` / `ata_tf_from_fis()`: exported conversion helpers between `struct ata_taskfile` and SATA register FIS byte layouts.
- `sata_link_debounce()`, `sata_link_resume()`, `sata_link_hardreset()`, `sata_std_hardreset()`: exported PHY reset and link-stabilization helpers used by reset code in `libata-eh.c` and host drivers.
- `sata_link_scr_lpm()`, `sata_set_spd()`, `sata_down_spd_limit()`: exported helpers for link power management and negotiated speed limiting.
- Sysfs/device-management helpers such as `ata_scsi_change_queue_depth()`, `ata_ncq_prio_supported()`, `ata_ncq_prio_enable()`, `ata_sas_queuecmd()`, and exported attribute groups like `ata_ncq_sdev_groups`.
- NCQ error helpers `ata_eh_get_ncq_success_sense()` and `ata_eh_analyze_ncq_error()`.
- `const struct ata_port_operations sata_port_ops`: baseline SATA port ops template inheriting from `ata_base_port_ops` and wiring in `ata_std_qc_defer` plus `sata_std_hardreset`.

## Control Flow
The lowest-level access path is SCR and FIS handling. SCR operations first check whether the target is the host link; host-link accesses call `ap->ops->scr_read/scr_write`, while PMP fan-out accesses delegate to `sata_pmp_scr_read/write()`. FIS conversion helpers are pure field marshaling in and out of the SATA register FIS layout.

Link bring-up and recovery revolve around `sata_link_hardreset()`. It first checks whether a new speed limit must be programmed, briefly powers down the PHY if necessary, issues COMRESET through `SCR_CONTROL`, resumes the link with `sata_link_resume()`, and optionally waits for readiness. If the host supports PMPs, the hardreset path intentionally returns `-EAGAIN` to force a follow-up SRST because some PMPs do not emit the expected post-reset D2H FIS. `sata_std_hardreset()` is the standard wrapper used in port operations when classification is deferred.

Power management flows through `sata_link_scr_lpm()`, which edits the IPM/SPM fields in `SCR_CONTROL` according to `enum ata_lpm_policy`, accounts for host capabilities such as `ATA_HOST_NO_PART`, and clears `SERR_PHYRDY_CHG` afterward. `sata_lpm_ignore_phy_events()` filters PHY events that are meaningless or likely spurious around LPM transitions.

Mid-layer integration is handled through sysfs helpers and queue controls. `ata_scsi_lpm_store()` updates `ap->target_lpm_policy` and schedules EH so the policy change is applied in recovery context. `ata_change_queue_depth()` validates the requested queue depth against device identify data and toggles `ATA_DFLAG_NCQ_OFF` before calling into SCSI. NCQ priority enablement similarly toggles `ATA_DFLAG_NCQ_PRIO_ENABLED` under the port lock.

Async runtime events are handled by `sata_async_notification()`. It reads and clears `SCR_NOTIFICATION`, then either reports ATAPI media changes directly or schedules EH when a PMP PHY-change event requires full recovery.

NCQ-specific failure analysis lives near the end of the file. `ata_eh_analyze_ncq_error()` detects unresolved NCQ device errors, reads SATA NCQ log page 10h with `ata_eh_read_log_10h()`, identifies the offending tag, attaches the result taskfile and optional autosense data to the failing queued command, and marks sibling QCs for retry. `ata_eh_get_ncq_success_sense()` separately consumes the "successful NCQ commands with sense" log page and synthesizes SCSI sense buffers for commands that completed successfully but carried ATA sense data.

## Dependencies
- Generic libata core via `<linux/libata.h>`, `"libata.h"`, and `"libata-transport.h"`.
- SCSI midlayer headers and APIs for sysfs attributes, queue-depth changes, sense-buffer construction, and command completion.
- PMP support from `libata-pmp.c` for downstream SCR access and port-multiplier-aware notification behavior.
- Low-level host driver callbacks in `struct ata_port_operations`, especially `scr_read`, `scr_write`, `set_lpm`, `qc_ncq_fill_rtf`, `em_show/store`, and software activity hooks.

## Integration Points
- Reset and recovery integration is direct: `libata-eh.c` relies on `sata_std_hardreset()`, `sata_link_hardreset()`, speed limiting, and LPM helpers.
- PMP integration is two-way: this file delegates fan-out SCR access to `libata-pmp.c`, while PMP recovery depends on the hardreset and link helper routines here.
- Sysfs attributes exported here form the user-visible control surface for link power management, NCQ priority, enclosure management messaging, software activity LEDs, and queue depth.
- SAS/libsas bridging uses `ata_sas_sdev_configure()` and `ata_sas_queuecmd()`, so the file also serves non-AHCI/libata transport integrations.

## Risks
- Reset logic must cope with hardware that ignores `SCR_CONTROL` writes or reports unstable `DET` states; the code includes retries and debounce heuristics, but poor controller behavior can still force speed downgrades or repeated EH.
- LPM policy changes and PHY event filtering are stateful. If `link->lpm_policy`, `link->flags`, or host capability flags are stale, the code may suppress genuine hotplug indications or wake links unnecessarily.
- NCQ log parsing assumes valid device log-page formats and tag correspondence with `link->sactive`. Corrupted logs or controller bugs can misattribute failures or cause retries on the wrong commands.
- Many helpers are lock-sensitive and used from mixed contexts (IRQ, EH thread, sysfs). Incorrect caller context in a host driver would break assumptions documented in the comments.

## Test/Build Signals
- This file exports a large API surface, including timing presets, SCR/FIS helpers, queue-depth management, NCQ-priority controls, async notification, NCQ EH analysis, and `sata_port_ops`; build breakage would surface widely.
- Runtime warnings and error logs provide the main validation signals: failed SCR accesses, invalid NCQ log headers, link resume anomalies, and queue-depth validation failures all emit diagnostics.
- Because several behaviors depend on live hardware state, effective validation requires integration coverage across plain SATA, PMP topologies, ATAPI media-change cases, NCQ devices, and sysfs-driven policy changes.
