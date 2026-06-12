# Research: sources/linux/drivers/scsi/pm8001/pm8001_sas.c

## Purpose

`pm8001_sas.c` implements the libsas-facing runtime behavior for the pm8001 driver. It handles reserved tag allocation, DMA allocation helper logic, PHY control, scan start/finish, command submission, CCB cleanup, device registration and deregistration, open-reject retry completion, and error-handling/task-management callbacks.

The file is protocol glue rather than chip-specific hardware formatting. It chooses the operation to perform based on libsas task/device state and then delegates hardware command construction to the active chip dispatch table.

## Important APIs and Data Structures

- Tag helpers: `pm8001_tag_alloc()`, `pm8001_tag_free()`, and `pm8001_find_tag()` manage reserved low tags and CCB lookup for tasks without block-layer request tags.
- `pm80xx_get_tag_opcodes()` and `pm80xx_show_pending_commands()` inspect outstanding CCBs and expose debug context, including ATA opcode/tag and whether the task was marked aborted.
- `pm8001_mem_alloc()` allocates coherent DMA memory with driver-required physical alignment and returns split high/low DMA address fields for firmware tables.
- `pm8001_phy_control()` implements libsas PHY operations: set link rate, hard/link reset, disable, release spinup hold, and get error counters.
- Command preparation helpers dispatch to `smp_req`, `sata_req`, `task_abort`, `ssp_tm_req`, and `ssp_io_req`.
- `pm8001_queue_command()` is the main I/O submission entry point. It validates device/port state, allocates a CCB, maps non-ATA scatterlists, increments the device running request count, and sends the command.
- Device helpers `pm8001_alloc_dev()`, `pm8001_find_dev()`, and `pm8001_free_dev()` manage slots in the HBA `devices` array.
- Error-management callbacks include `pm8001_abort_task()`, `pm8001_lu_reset()`, `pm8001_I_T_nexus_reset()`, `pm8001_I_T_nexus_event_handler()`, `pm8001_clear_task_set()`, and `pm8001_query_task()`.

## Control Flow

Scanning starts with `pm8001_scan_start()`. For chip 8001 it sends SAS reinitialization, then starts each PHY through `phy_start_req()` and waits for the per-PHY enable completion. `pm8001_scan_finished()` waits at least one second, drains libsas discovery work, and reports scan completion.

I/O enters through `pm8001_queue_command()`. The function handles missing ports and fatal-controller state by completing or rejecting tasks early. Under the HBA lock it checks that the low-level device and port are still attached, allocates a CCB, maps scatter-gather entries for non-ATA tasks, stores the CCB in `task->lldd_task`, increments `running_req`, and calls `pm8001_deliver_command()`. The dispatcher selects SMP, SSP, SSP task-management, SATA/STP, or internal-abort hardware request functions. On delivery failure it decrements `running_req`, unmaps DMA when needed, frees the CCB, and returns the error.

Normal completion cleanup is centralized by `pm8001_ccb_task_free()`. It unmaps non-ATA scatterlists, unmaps SMP request/response buffers, emits trace data for ATA commands, clears `task->lldd_task`, and frees the CCB/tag. The header inline `pm8001_ccb_task_free_done()` adds the final `task_done()` call.

Device discovery enters through `pm8001_dev_found()`, which allocates a `pm8001_device`, attaches it to `domain_device->lldd_dev`, determines expander or directly attached PHY identity, sends `reg_dev_req()`, waits for completion, delays briefly for SAS end devices, and marks runtime mode. Device removal enters through `pm8001_dev_gone()`, which waits for running requests to drain by issuing an internal abort when necessary, deregisters the firmware device ID, clears local PHY attachment state for non-expander devices, frees the device slot, and clears `dev->lldd_dev`.

PHY control rejects operations when the chip reports fatal errors. Link-rate and reset requests start a disabled PHY first, wait for enable completion, then issue the requested PHY control command. Disable synthesizes libsas disconnect/loss-of-signal notifications before stopping the PHY. Event retrieval reads PHY error counters through BAR-mapped registers and uses BAR4 shifting on chip 8001.

Error handling uses libsas task-management APIs where possible and chip dispatch functions where firmware state changes are required. SSP aborts call `sas_abort_task()` plus internal abort. SATA/STP aborts have a special chip 8006 recovery path that sets device recovery state, hard-resets the PHY, waits for port reset, aborts all device commands, waits for slow-task completion, and restores operational state. Other SATA/STP aborts detach the CCB task pointer before firmware abort to avoid completion/free races.

## Dependencies

- libsas task, device, PHY, and task-management APIs: `sas_abort_task()`, `sas_execute_internal_abort_*()`, `sas_phy_reset()`, `sas_lu_reset()`, `sas_query_task()`, `sas_clear_task_set()`, `sas_drain_work()`, and libsas device/port structures.
- libata integration for STP/SATA tasks: `ata_queued_cmd`, NCQ tag detection, ATA task opcodes, and `sas_protocol_ata()`.
- DMA mapping APIs for task scatterlists and SMP request/response buffers.
- Kernel synchronization primitives: spinlocks, atomics, completions, memory barriers, and sleeps.
- Hardware dispatch callbacks from `pm8001_hba_info->chip->dispatch`, including PHY operations, I/O request builders, device registration, device state changes, hardware event ACK, and fatal-error checks.
- Trace/debug integration through `pm80xx_tracepoints.h` and `pm8001_dbg()`.

## Integration Points

- Functions in this file are registered from `pm8001_init.c` through `pm8001_transport_ops` and `pm8001_sht`.
- `pm8001_queue_command()` depends on `pm8001_ccb_alloc()` from `pm8001_sas.h` and CCB/tag storage allocated by `pm8001_init_ccb_tag()` in `pm8001_init.c`.
- Device registration and deregistration depend on firmware completions that update `pm8001_device->device_id` and signal `dcompletion`.
- Error paths integrate with libsas recovery by returning `TMF_RESP_*` statuses and using libsas internal abort/reset helpers.
- `pm80xx_get_local_phy_id()` is shared with other driver components to resolve a local PHY for direct or expander-attached devices.
- `pm8001_port_formed()` assigns `sas_port->lldd_port`, which later I/O submission requires for port attachment checks.

## Risks

- Several operations wait synchronously for completions while relying on firmware events. Missing or reordered completion paths can hang discovery, PHY control, device registration, or error recovery.
- Locking is delicate around `pm8001_queue_command()`, `pm8001_dev_gone_notify()`, and `pm8001_open_reject_retry()`, especially where locks are dropped to call `task_done()` or issue internal aborts.
- `running_req` must be decremented exactly once per submitted command. Abort, retry, device-gone, and completion races can leak or underflow request accounting if changed carelessly.
- SATA/STP abort recovery has chip-specific behavior and explicitly protects against races with libsas freeing `sas_task`; preserving `ccb->task = NULL` semantics is important.
- `pm8001_phy_control()` assumes `funcdata` is valid for `PHY_FUNC_SET_LINK_RATE`; callers must respect the libsas contract.
- `pm8001_dev_found_notify()` sends `reg_dev_req()` even if expander PHY lookup failed and `res` was set, because the function does not immediately branch out after the failure. That may be intentional legacy behavior but is a review hotspot.
- `pm8001_mem_alloc()` returns the original DMA handle in `*pphys_addr` while high/low fields are aligned; freeing code must use the original handle and allocation size.

## Test and Build Signals

- Build should verify the libsas callback signatures match declarations in `pm8001_sas.h` and registrations in `pm8001_init.c`.
- Runtime scan tests should show PHY start completions, libsas discovery finishing after `sas_drain_work()`, and successful firmware device registration.
- I/O tests should cover SSP, SMP, SATA, STP, NCQ, and internal-abort paths, with DMA mapping/unmapping balanced and no stale `task->lldd_task`.
- Error-handling tests should exercise SSP abort/query/LU reset, SATA/STP abort, chip 8006 SATA reset recovery, device-gone with outstanding requests, and fatal-error short-circuit behavior.
- Debug signals include meaningful pending-command dumps, tracepoints on ATA completion cleanup, correct open-reject retry status, and no hung completions during PHY disable/reset or device deregistration.
