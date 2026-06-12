# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.c

## Purpose
Implements runtime diagnostic trigger evaluation for MPT3SAS controllers. It detects configured master, MPI event, SCSI sense, and MPI status/loginfo trigger conditions, releases the trace diagnostic buffer, records trigger metadata, and notifies user space through the controller event log path.

## Important APIs/Data Structures
Public entry points are `mpt3sas_process_trigger_data`, `mpt3sas_trigger_master`, `mpt3sas_trigger_event`, `mpt3sas_trigger_scsi`, and `mpt3sas_trigger_mpi`. They consume trigger configuration stored on `struct MPT3SAS_ADAPTER`, including `diag_trigger_master`, `diag_trigger_event`, `diag_trigger_scsi`, `diag_trigger_mpi`, `diag_buffer_status`, `diag_trigger_active`, `diag_trigger_lock`, and `htb_rel`. Event payloads use `struct SL_WH_TRIGGERS_EVENT_DATA_T` and its trigger-specific union members from the matching header.

## Control Flow
Each trigger function first takes `diag_trigger_lock`, checks that the trace buffer is registered and not already released, rejects duplicate active triggers, then scans the configured entries for a match. On a match it marks `diag_trigger_active`, builds trigger event data, and either sends a trigger-data event or raises the fake diagnostic trigger event directly for fault/reset master triggers. `mpt3sas_process_trigger_data` releases the trace buffer when needed, copies trigger details into `ioc->htb_rel`, and calls `_mpt3sas_raise_sigio`, which allocates an `Mpi2EventNotificationReply_t`, logs `MPI3_EVENT_DIAGNOSTIC_TRIGGER_FIRED`, then clears `diag_trigger_active`.

## Dependencies
Depends on kernel allocation, locking, PCI/basic I/O headers, and MPT3SAS base/control APIs. It calls `mpt3sas_send_diag_release`, `mpt3sas_send_trigger_data_event`, and `mpt3sas_ctl_add_to_event_log`, all provided outside this file through the mpt3sas core/control layers.

## Integration Points
The trigger handlers are called by other mpt3sas paths when firmware faults, adapter resets, task management, device removal, firmware events, SCSI sense data, or MPI completions are observed. User-space tools see the result through diagnostic buffer release metadata and the driver event log.

## Risks
Trigger processing relies on precise lock lifetime around `diag_trigger_active`; missed clearing can suppress later triggers. Master fault/reset triggers bypass buffer registration checks, so they must keep event data valid even during exceptional controller states. Wildcards for SCSI ASC/ASCQ and MPI loginfo can make broad trigger rules noisy. Allocation failure in `_mpt3sas_raise_sigio` still clears the active flag, so notification can be dropped.

## Test/Build Signals
Build requires the trigger data types from `mpt3sas_trigger_diag.h` through `mpt3sas_base.h`. Runtime validation should configure each trigger class, inject matching and non-matching events, verify one event per active trigger, confirm trace buffer release state and `htb_rel` fields, and test reset/fault cases where normal trace-buffer checks are bypassed.
