# Research: sources/linux/drivers/scsi/fnic/fnic.h

## Purpose

`fnic.h` is the central private driver header for the Cisco fnic FCoE HBA driver. It defines driver identity, PCI IDs, I/O flags, reset and RSCN state enums, logging macros, interrupt indexes, core per-command and per-adapter data structures, exported globals, driver function prototypes, SCSI iteration helpers, and optional frame dump helpers.

## Important APIs/Data Structures

- Driver constants include `DRV_NAME`, `DRV_DESCRIPTION`, `DRV_VERSION`, queue limits, reset timeouts, tag bit masks, queue-depth defaults, and target limits.
- `struct fnic_cmd_priv` is the private per-SCSI-command state containing `io_req`, I/O request state, flags, abort status, and LUN reset status.
- `fnic_priv()` and `fnic_flags_and_state()` provide access to per-command private state.
- State enums cover reset progress, RSCN classification, PC-RSCN handling, fnic operating state, fnic role, and event types.
- Logging macros `FNIC_MAIN_DBG`, `FNIC_FCS_DBG`, `FNIC_FIP_DBG`, `FNIC_SCSI_DBG`, and `FNIC_ISR_DBG` gate subsystem logs through `fnic_log_level`.
- Interrupt enums define INTx and MSI-X indexes for receive, work queue, copy work queue, notify, and error interrupts.
- `struct fnic_msix_entry`, `struct fnic_frame_list`, `struct fnic_event`, and `struct fnic_cpy_wq` support interrupt setup, frame queues, event queues, and copy work queue state.
- `struct fnic` is the main per-adapter object. It owns the iport, SCSI host, vNIC resources, queues, completion queues, interrupts, locks, timers, work items, frame pools, tport event lists, reset state, FIP state, statistics, and hardware/firmware configuration.
- Function prototypes expose interrupt management, queue completion handlers, SCSI entry points, reset/abort helpers, FDLS/FIP handling, debugfs, link handling, target cleanup, and I/O counting utilities.
- `fnic_scsi_io_iter()` wraps `scsi_host_busy_iter()` with fnic-specific callback context.
- Debug-only helpers dump raw bytes and FC frame metadata.

## Control Flow

This file does not implement the main driver flow, but it defines the shared control objects used everywhere. Driver probe/init code allocates and initializes `struct fnic`. SCSI queueing attaches `struct fnic_cmd_priv` to each command. Interrupt and workqueue paths dispatch receive, transmit, copy-work-queue, FIP, link, frame, flush, reset, and tport work through the function prototypes and `struct fnic` work fields. FDLS/FIP code uses `fnic_lock`, timers, frame pools, frame queues, and the embedded `iport`.

## Dependencies

- Includes Linux interrupt, network device, workqueue, bit operations, SCSI command, SCSI transport, FC frame, and multiple local fnic/vNIC headers.
- Depends on `fnic_fdls.h` for `struct fnic_iport_s` embedded in `struct fnic`.
- Shares public globals such as `fnic_event_queue`, `fnic_fip_queue`, log-level flags, PC-RSCN controls, and reset workqueue/list objects.
- Provides declarations used by `fdls_disc.c`, `fip.c`, and `fnic_attrs.c`.

## Integration Points

All listed implementation files integrate through `struct fnic`: `fip.c` uses FIP timers, VLAN list, `set_vlan`, and FIP work; `fdls_disc.c` uses `iport`, frame pools, tport event list, locks, and reset/link fields; `fnic_attrs.c` reads adapter and iport state for sysfs; descriptor headers ultimately feed completion handlers declared here. The function prototypes connect this subset to SCSI midlayer entry points, firmware registration, vNIC queues, and FC transport.

## Risks

- `struct fnic` is large and cross-cutting; lock ownership and state transitions must be respected by all users.
- Many fields are protected by different locks or implied contexts. Misusing `fnic_lock`, `sgreset_lock`, queue locks, or `vlans_lock` can race timers, workqueues, and interrupt handlers.
- State flags combine host blocking and firmware reset conditions; incorrect flag use can admit I/O during reset or block it unnecessarily.
- Debug dump helper assumes lengths are multiples large enough for 8-byte chunks.
- Because many functions are declared here but implemented elsewhere, signature drift can break large portions of the driver.

## Test/Build Signals

- Build coverage must compile all fnic translation units against this central header.
- Runtime signals include successful probe, interrupt setup, SCSI queueing, FIP/FDLS discovery, target registration, reset recovery, debugfs/sysfs exposure, and clean unload.
- Lockdep, KASAN, and race-oriented testing are especially relevant because `struct fnic` coordinates timers, workqueues, interrupts, and SCSI callbacks.
