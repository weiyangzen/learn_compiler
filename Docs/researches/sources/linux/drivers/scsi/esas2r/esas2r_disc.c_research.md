# Research: sources/linux/drivers/scsi/esas2r/esas2r_disc.c

## Purpose

`esas2r_disc.c` implements device discovery for RAID groups, partitions, and pass-through devices. It maintains a small state machine in `struct esas2r_disc_context`, issues VDA management and tunneled HBA ioctl requests through the shared `general_req`, and updates the adapter target database only after discovery events and wait periods have been processed.

## Important APIs/Data Structures

- `esas2r_disc_initialize()` resets discovery flags and derives initial wait time/count from cached NVRAM.
- `esas2r_disc_queue_event()` records discovery events such as `DCDE_DEV_SCAN` and `DCDE_DEV_CHANGE`.
- `esas2r_disc_start_port()` starts a discovery pass when no discovery is active and selects the initial state.
- `esas2r_disc_check_for_work()` services polled interrupts, starts waiting discovery, waits for a running discovery request, handles timeouts, and continues the state machine.
- `esas2r_disc_check_complete()` determines when device wait time/count requirements are met and schedules full scans.
- `esas2r_disc_continue()` dispatches the state machine states `DCS_BLOCK_DEV_SCAN`, `DCS_RAID_GRP_INFO`, `DCS_PART_INFO`, `DCS_PT_DEV_INFO`, `DCS_PT_DEV_ADDR`, `DCS_DEV_RMV`, `DCS_DEV_ADD`, and `DCS_DISC_DONE`.
- Callback pairs such as `esas2r_disc_block_dev_scan()` / `_cb`, `esas2r_disc_raid_grp_info()` / `_cb`, `esas2r_disc_part_info()` / `_cb`, and pass-through info/address callbacks issue one request and advance state on completion.
- `esas2r_disc_fix_curr_requests()` updates deferred SCSI requests after discovery, either translating to new firmware virtual target IDs or completing with `RS_SEL`.

## Control Flow

Discovery begins with `esas2r_disc_initialize()`, which may force a wait for devices after chip reset or power management. Timer or polling code calls `esas2r_disc_check_complete()` until either the configured wait count is reached, the wait time expires, or a full scan becomes mandatory. Events are queued in `disc_ctx.disc_evt`; `esas2r_disc_start_port()` converts them into a state and marks `AF_DISC_IN_PROG`.

For a full scan, the file first issues `VDAMGT_DEV_SCAN`, then enumerates RAID groups with `VDAMGT_GRP_INFO`, enumerates partitions in online/degraded groups with `VDAMGT_PART_INFO`, and finally enumerates pass-through devices with `VDAMGT_DEV_PT_INFO`. Pass-through devices with a physical ID require a tunneled HBA ioctl to fetch port and unique addresses before `esas2r_targ_db_add_pthru()` is called. For device-change events, it first removes targets marked `TS_NOT_PRESENT`, then walks targets marked `TS_PRESENT` and either adds RAID entries directly or fetches pass-through backend addresses.

## Dependencies

The file depends on `esas2r.h` for request helpers, adapter and discovery context definitions, target database APIs, VDA status constants, management subfunctions, locking, and logging. It also depends on the shared request submission and completion paths implemented in `esas2r_io.c` and `esas2r_int.c`, plus the VDA structures from `atvda.h` exposed through the header.

## Integration Points

- Interrupt completion calls the request callbacks in this file, which advance discovery under `mem_lock`.
- Timer and initialization paths call `esas2r_disc_check_complete()`, `esas2r_disc_check_for_work()`, and `esas2r_disc_start_waiting()`.
- Target database integration occurs through `esas2r_targ_db_add_raid()`, `esas2r_targ_db_add_pthru()`, `esas2r_targ_db_remove()`, `esas2r_targ_db_find_by_virt_id()`, `esas2r_targ_db_report_changes()`, and `esas2r_targ_db_get_tgt_cnt()`.
- I/O deferral integration occurs through `esas2r_disc_fix_curr_requests()`, which rewrites or fails queued SCSI requests after discovery settles.

## Risks

- Discovery uses the shared `general_req`; stale `interrupt_cx`, callback, or request-table state could corrupt later discovery or init operations.
- The state machine depends on callback re-entry when not polled. Locking around `mem_lock` and calls back into `esas2r_disc_continue()` must avoid deadlocks and missed events.
- Device wait behavior is time-sensitive. Too short a wait can report removals before devices arrive; too long a wait can delay SCSI visibility.
- Scan-generation changes restart parts of enumeration. Missing a `RS_SCAN_GEN` transition can add stale targets.
- Pass-through address discovery uses a fixed `ESAS2R_DISC_BUF_LEN` buffer and custom physical-address callback; length mistakes would break the tunneled ioctl DMA.
- `esas2r_disc_fix_curr_requests()` assumes deferred requests have stable original `target_id` indexes into `targetdb`.

## Test/Build Signals

There are no local unit tests. Build coverage requires successful compilation with `esas2r.h` prototypes and target database symbols. Runtime signals include logs for discovery start/done, warnings on management request failures, correct target add/remove reports, and absence of request timeouts in `esas2r_disc_check_for_work()`.
