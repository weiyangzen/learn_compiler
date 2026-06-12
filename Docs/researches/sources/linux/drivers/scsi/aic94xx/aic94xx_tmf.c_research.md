# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_tmf.c

## Purpose

`aic94xx_tmf.c` implements AIC94xx task management and nexus-clearing operations. It sends internal SCBs for abort task, query task, abort task set, clear task set, LU reset, I_T nexus reset, adapter/port clear nexus, and per-task clear-nexus recovery.

The file is the driver's main SCSI/SAS error recovery path.

## Important APIs and Data Structures

Public functions include `asd_clear_nexus_ha`, `asd_clear_nexus_port`, `asd_I_T_nexus_reset`, `asd_abort_task`, `asd_abort_task_set`, `asd_clear_task_set`, `asd_lu_reset`, and `asd_query_task`.

Important internal helpers are `asd_enqueue_internal`, `asd_clear_nexus_I_T`, `asd_clear_nexus_I_T_L`, `asd_clear_nexus_tag`, `asd_clear_nexus_index`, `asd_clear_nexus`, `asd_initiate_ssp_tmf`, `asd_get_tmf_resp_tasklet`, `asd_tmf_tasklet_complete`, and timeout callbacks for clear-nexus/TMF operations.

`struct tasklet_completion_status` is the local bridge between asynchronous ASCB completions and synchronous TMF callers. It stores done-list opcode, TMF response state, returned tag validity, and tag value.

## Control Flow

Internal TMF commands use `asd_enqueue_internal`, which installs a completion callback and timeout callback, arms the ASCB timer, posts the ASCB, and lets the caller wait on a stack completion.

Clear-nexus operations use `CLEAR_NEXUS_PRE` and `CLEAR_NEXUS_POST` macros to allocate an ASCB, build a `CLEAR_NEXUS` SCB, post it, wait for completion, translate `TC_NO_ERROR` to `TMF_RESP_FUNC_COMPLETE`, and free on post errors. Variants select adapter, port, I_T, I_T_L, tag, or transaction-context nexus values.

`asd_I_T_nexus_reset` suspends I_T transmission, performs a SAS PHY reset with reset type chosen by device protocol, waits for settle, clears outstanding commands while suspended, then retries resume up to three times.

`asd_abort_task` checks whether the target task already completed, builds `SCB_ABORT_TASK`, fills SSP TMF fields when needed, posts and waits. If the abort reaches the device and succeeds, it clears the task nexus; otherwise it interprets firmware TMF errors such as no tag, tag free, no connection handle, no context, invalid frame, or task done. On success it detaches and frees the target ASCB.

`asd_initiate_ssp_tmf` builds `INITIATE_SSP_TMF` or `QUERY_SSP_TASK`, waits for completion, and maps done-list/TMF response codes into libsas TMF results. Task-set and LU reset wrappers call it and then clear the I_T_L nexus on success.

## Dependencies

This file depends on `aic94xx.h`, `aic94xx_sas.h`, and `aic94xx_hwi.h`. It uses libsas task management constants, SAS task state flags, `sas_phy_reset`, `sas_get_local_phy`, `sas_put_local_phy`, completions, timers, spinlocks, and ASCB posting/allocation helpers.

It depends on SCB formats from `aic94xx_sas.h`, especially `abort_task`, `clear_nexus`, and `initiate_ssp_tmf`, and on done-list completion opcodes returned by firmware.

## Integration Points

The file integrates with libsas error handling callbacks. It also integrates tightly with `aic94xx_task.c` through `task->lldd_task`, ASCB transaction indexes, ASCB tags returned from response IUs, and task state flags.

It uses EDB response buffers through `asd_get_tmf_resp_tasklet`, then invalidates them via `asd_invalidate_edb` from `aic94xx_scb.c`. It uses the same sequencer posting path as normal tasks, but with synchronous waiting and timers.

## Risks

The file uses stack completions and stack `tasklet_completion_status` objects. Correct timer deletion and completion ordering are critical; timeout callbacks do not free ASCBs, while successful tasklets do.

Abort handling races with normal task completion. The target ASCB's `completion` pointer is temporarily assigned so completion handlers can wake abort code, and it must be cleared before returning.

Clear-nexus macro flow hides allocation, posting, waiting, and cleanup details. Any future modification must preserve the `out_err` label and avoid returning while leaving an ASCB posted or timer armed.

Some recovery decisions assume firmware done-list opcodes precisely indicate whether a task was delivered, already complete, missing, or unsupported. Wrong interpretation can leak tasks or report successful aborts for commands still active.

## Test and Build Signals

Build signals include successful compilation against libsas TMF constants, timer/completion APIs, and SCB union fields.

Runtime validation should cover aborting pending SSP tasks, aborting already-completed tasks, query task, abort task set, clear task set, LU reset, SATA/STP I_T nexus reset, SSP hard reset, clear-nexus by tag and transaction context, TMF timeout behavior, no-context/no-tag firmware responses, and recovery when normal completion races with abort.
