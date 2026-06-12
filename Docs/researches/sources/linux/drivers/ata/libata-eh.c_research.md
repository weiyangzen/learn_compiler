# Research: sources/linux/drivers/ata/libata-eh.c

## Purpose
`libata-eh.c` is libata's central error-handling engine. It collects fault context from failed queued commands and link state, classifies failures, chooses recovery actions, drives reset/revalidation/device-reconfiguration loops, manages suspend/resume side effects, and completes or retries SCSI commands after recovery. This file is the orchestration layer that turns low-level ATA/SATA fault signals into coherent port/device recovery behavior.

## Important APIs/Data Structures
- Timeout policy tables such as `ata_eh_reset_timeouts[]`, `ata_eh_identify_timeouts[]`, `ata_eh_revalidate_timeouts[]`, and `ata_eh_cmd_timeout_table[]`. These map internal EH command classes to escalating retry timeouts.
- `struct ata_eh_context` and `struct ata_eh_info` are the dominant state carriers, although their definitions live elsewhere. This file reads and mutates fields like `i.action`, `i.err_mask`, `i.flags`, `i.dev_action[]`, `classes[]`, `tries[]`, `cmd_timeout_idx[][]`, `saved_xfer_mode[]`, `saved_ncq_enabled`, and `last_reset`.
- Scheduling and state helpers: `ata_qc_schedule_eh()`, `ata_port_schedule_eh()`, `ata_eh_set_pending()`, `ata_port_wait_eh()`, `ata_port_freeze()`, `ata_eh_freeze_port()`, `ata_eh_thaw_port()`, `ata_link_abort()`, and `ata_port_abort()`.
- Analysis/reporting helpers: `ata_eh_autopsy()`, `ata_eh_link_autopsy()`, `ata_eh_report()`, `ata_eh_analyze_serror()`, `ata_eh_analyze_tf()`, `ata_eh_analyze_ncq_error()` integration, and speed-down policy via `ata_eh_speed_down()`.
- Recovery primitives: `ata_eh_reset()`, `ata_eh_revalidate_and_attach()`, `ata_eh_set_mode()`, `ata_eh_maybe_retry_flush()`, `ata_eh_handle_dev_fail()`, and the top-level `ata_eh_recover()`.
- Completion path: `ata_eh_finish()`, `ata_eh_qc_complete()`, and `ata_eh_qc_retry()`.
- Standard entrypoint: `ata_std_error_handler(struct ata_port *ap)`.

## Control Flow
The file implements a full EH lifecycle.

First, an error is scheduled. Interrupt or timeout paths call `ata_qc_schedule_eh()` or `ata_port_schedule_eh()`, which mark commands with `ATA_QCFLAG_EH`, set `ATA_PFLAG_EH_PENDING`, optionally start the fast-drain timer, and hand control to the SCSI EH framework. `ata_port_wait_eh()` lets other contexts block until the current recovery run is finished.

When EH starts, `ata_std_error_handler()` is the usual entry point for non-PMP ports. It optionally disables built-in hardreset support when SCR access is unavailable, then runs three phases: `ata_eh_autopsy()`, `ata_eh_report()`, and `ata_eh_recover()`, followed by `ata_eh_finish()`.

`ata_eh_autopsy()` walks links and queued commands to determine what went wrong. `ata_eh_link_autopsy()` reads and analyzes SATA SError, invokes NCQ log analysis, fetches success-path sense data when needed, folds command-local taskfile analysis into aggregate link actions, decides whether failures are retryable, chooses between reset and revalidation, and records enough error history to support later speed-down decisions. Slave-link autopsy results are folded back into the master link, and PMP topologies force host-link autopsy to run last.

`ata_eh_report()` is the user-visible diagnostics stage. It prints exception summaries, SError decodes, failed ATA commands or ATAPI CDBs, result taskfiles, and detailed status/error bits unless the link was marked quiet.

`ata_eh_recover()` is the main recovery loop. It initializes retry budgets, processes detach/probe requests, optionally re-enables disabled links, and decides which links can skip work through `ata_eh_skip_recovery()`. It then performs resets for links with `ATA_EH_RESET` by calling `ata_eh_reset()`.

`ata_eh_reset()` is itself a substantial state machine. It enforces cooldown spacing between resets, forces devices back to PIO0 timing before touching the bus, runs optional `prereset`, prefers hardreset over softreset when available, can hardreset slave links, issues follow-up SRST when hardreset semantics require it, reapplies class overrides, records observed SATA speed, thaws the port, clears cached SError, cross-checks online state against classification results to catch hotplug/misclassification races, and schedules post-reset revalidation. On repeated failure it sleeps between retries, may drop link speed, and can return `-ERESTART` to force outer PMP-level recovery.

After reset, `ata_eh_revalidate_and_attach()` revalidates existing devices, wakes deep-sleep links if necessary, probes newly vacant slots, attaches PMPs through `sata_pmp_attach()` when a new PMP is discovered, triggers cable detection after post-reset PATA identification ordering, and configures new devices. `ata_eh_set_mode()` then programs transfer modes while tracking whether the resulting mode should be marked dubious. Additional cleanup steps include `atapi_eh_clear_ua()` for ATAPI unit attention, `ata_eh_maybe_retry_flush()` for failed FLUSH commands, per-device `ATA_EH_SET_ACTIVE` power transitions, and link LPM reconciliation through `ata_eh_link_set_lpm()`.

If any device-level step fails, `ata_eh_handle_dev_fail()` decrements retries, may schedule reprobe, may slow the link or transfer mask, and eventually disables or detaches dead devices. `ata_eh_recover()` loops until no links report outstanding failures or the port is unloading/fatally broken.

Finally, `ata_eh_finish()` walks all queued commands flagged for EH and decides whether each should be completed, retried with preserved sense, or retried with synthesized success semantics. It also verifies `ap->nr_active_links` drains to zero.

Power-management-specific tails live under `CONFIG_PM`. `ata_eh_handle_port_suspend()` and `ata_eh_handle_port_resume()` reuse EH context to coordinate drive standby, ZPODD handling, port freeze/resume callbacks, ACPI notifications, and state-flag transitions during suspend and resume.

## Dependencies
- Core kernel and SCSI EH infrastructure: block layer abort paths, `scsi_schedule_eh()`, `scsi_eh_finish_cmd()`, `scsi_host_in_recovery()`, command formatting, and sense handling.
- Generic libata core from `<linux/libata.h>` and `"libata.h"`, including queued command iteration, taskfile execution, device revalidation/configuration, power-state helpers, NCQ helpers, and transport/hotplug integration.
- SATA/PMP helpers from `libata-sata.c` and `libata-pmp.c`, especially SCR access, hardreset behavior, speed limiting, LPM application, and PMP attach/recovery semantics.
- Tracepoints from `<trace/events/libata.h>` are embedded across schedule, freeze, reset, and autopsy paths.

## Integration Points
- This file is the hub between low-level host-driver callbacks in `struct ata_port_operations` and generic midlayer recovery. Host drivers plug in `freeze`, `thaw`, `reset`, `set_mode`, `set_piomode`, `port_suspend`, `port_resume`, and related callbacks that this file sequences.
- SCSI-visible behavior is finalized here: queued command completion, retries, hotplug signaling, media-change side effects, and queue draining all depend on EH outcomes in this file.
- `ata_std_error_handler()` is the default error handler for non-PMP ports, while PMP-capable ports reuse many helpers here from `libata-pmp.c`.
- Build-time PM support changes behavior significantly by enabling the suspend/resume handlers at the end of the file.

## Risks
- This is a large, stateful recovery engine with many interdependent flags. Incorrect assumptions about `eh_context`, queued command flags, or link/device state can cause endless EH loops, missed retries, accidental device disablement, or failure to recover hotplug events.
- Recovery decisions are intentionally conservative and can reduce performance permanently by slowing SATA speed, dropping transfer mode, disabling NCQ, or disabling LPM after repeated errors.
- The code assumes low-level callbacks honor locking and timing contracts. A misbehaving host driver can make resets, postreset classification, or freeze/thaw transitions unreliable in ways the generic EH loop can only partially mitigate.
- PMP, slave-link, suspend/resume, ATAPI autosense, and FLUSH retry paths all add specialized branches that are easy to under-test and hard to reason about in combination.

## Test/Build Signals
- The file exports many core EH symbols, including `ata_scsi_error`, `ata_scsi_port_error_handler`, `ata_port_wait_eh`, `ata_qc_schedule_eh`, `ata_std_sched_eh`, `ata_port_schedule_eh`, `ata_link_abort`, `ata_port_abort`, `ata_port_freeze`, `ata_eh_freeze_port`, `ata_dev_disable`, `ata_eh_detach_dev`, `ata_eh_autopsy`, `ata_eh_report`, `ata_eh_reset`, `ata_eh_recover`, `ata_eh_finish`, and `ata_std_error_handler`; broad build linkage depends on them.
- Tracepoints and verbose error logs are primary runtime observability signals. The file emits detailed diagnostics for exceptions, failed commands, reset retries, speed-down decisions, and PM transitions.
- There are no local unit tests here. Validation depends on kernel build coverage plus integration scenarios that exercise timeouts, NCQ errors, hotplug, PMP fan-out, ATAPI sense, suspend/resume, and repeated recovery retries.
