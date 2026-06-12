# Research: sources/linux/drivers/scsi/pm8001/pm8001_hwi.c

## Purpose

`pm8001_hwi.c` is the SPC/pmc8001 hardware interface implementation. It initializes firmware-facing MPI configuration tables, manages inbound and outbound IOMB rings, handles interrupts and outbound completions/events, translates libsas SSP/SMP/SATA tasks into firmware requests, performs chip reset and BAR-shift register access, and provides chip dispatch callbacks through `pm8001_8001_dispatch`.

## Important APIs and Data Structures

- `pm8001_8001_dispatch` is the exported `struct pm8001_dispatch` implementation for the `pmc8001` chip path.
- Queue helpers include `pm8001_mpi_msg_free_get()`, `pm8001_mpi_build_cmd()`, `pm8001_mpi_msg_consume()`, `pm8001_mpi_msg_free_set()`, and `process_oq()`.
- Initialization helpers read and update firmware tables: `read_main_config_table()`, `read_general_status_table()`, `read_inbnd_queue_table()`, `read_outbnd_queue_table()`, `init_default_table_values()`, `update_main_config_table()`, `update_inbnd_queue_table()`, and `update_outbnd_queue_table()`.
- Reset and readiness helpers include `check_fw_ready()`, `mpi_init_check()`, `mpi_uninit_check()`, `soft_reset_ready_check()`, `pm8001_chip_soft_rst()`, and `pm8001_hw_chip_rst()`.
- Request builders map libsas tasks and maintenance commands to IOMB payloads: `pm8001_chip_ssp_io_req()`, `pm8001_chip_smp_req()`, `pm8001_chip_sata_req()`, `pm8001_chip_phy_start_req()`, `pm8001_chip_phy_stop_req()`, `pm8001_chip_reg_dev_req()`, `pm8001_chip_dereg_dev_req()`, `pm8001_chip_phy_ctl_req()`, `pm8001_chip_abort_task()`, `pm8001_chip_ssp_tm_req()`, `pm8001_chip_get_nvmd_req()`, `pm8001_chip_set_nvmd_req()`, `pm8001_chip_fw_flash_update_req()`, `pm8001_chip_set_dev_state_req()`, and `pm8001_chip_sas_re_initialization()`.
- Completion/event handlers include SSP, SATA, SMP, task abort, device registration, NVMD, flash update, PHY, general, and hardware-event paths.
- Core shared data structures include `struct pm8001_hba_info`, inbound/outbound queue tables, `struct pm8001_ccb_info`, `struct pm8001_device`, `struct pm8001_phy`, and the packed IOMB structures from `pm8001_hwi.h`.

## Control Flow

- Chip initialization checks firmware scratchpad readiness, locates MPI tables from scratchpad/register offsets, initializes DMA-backed inbound/outbound queue tables, writes those tables back to firmware, applies PHY tuning for eligible devices, signals `SPC_MSGU_CFG_TABLE_UPDATE`, validates MPI state, and configures interrupt coalescing registers.
- Inbound command submission locks the selected inbound queue, checks for a free IOMB, copies the payload behind an MPI header, writes a valid header with opcode/category/response queue, then updates the producer index doorbell.
- Interrupt handling disables the vector, drains the outbound queue with `process_oq()`, dispatches each message by outbound opcode in `process_one_iomb()`, frees consumed entries by updating the outbound consumer index, and re-enables interrupts.
- SSP/SATA/SMP completions decode firmware status into `task_status_struct` fields, update libsas task state, decrement per-device `running_req` counters where appropriate, free CCBs/tags, and call `task_done()` or use `pm8001_ccb_task_free_done()`.
- Error events may queue deferred work through `pm8001_handle_event()`. `pm8001_work_fn()` performs task queries, local aborts, I_T nexus resets, open-reject retry handling, NCQ link aborts, and fatal-error cleanup outside interrupt context.
- Hardware events update `pm8001_phy`/`pm8001_port` state, copy identify/FIS frames, notify libsas via `sas_notify_phy_event()` or `sas_notify_port_event()`, and send firmware event acknowledgements for selected events.
- NVMD and firmware update requests allocate internal CCBs and context objects, use DMA regions `NVMD` or `FW_FLASH`, send the relevant IOMB, then response handlers copy data, free contexts, and complete `pm8001_ha->nvmd_completion`.
- Soft reset first uninitializes MPI, may trigger NMI readiness through RB6, masks/clears interrupts, toggles GSM and top-level reset bits through shifted BAR access, waits for firmware scratchpad toggles, clears outbound registers, and rechecks readiness.

## Dependencies

- Includes `linux/slab.h`, `pm8001_sas.h`, `pm8001_hwi.h`, `pm8001_chips.h`, `pm8001_ctl.h`, and `pm80xx_tracepoints.h`.
- Uses libsas and SCSI task types (`struct sas_task`, `struct domain_device`, `struct asd_sas_phy`, task status constants, `sas_notify_*`, `sas_ssp_task_response()`).
- Uses PCI/MMIO helpers and driver wrappers such as `pm8001_cr32()`, `pm8001_cw32()`, `pm8001_mr32()`, `pm8001_mw32()`, `pm8001_read_32()`, and `pm8001_write_32()`.
- Uses DMA APIs for SMP buffers and scatter/gather helpers for SSP/SATA PRDs.
- Calls broader-driver helpers such as `pm8001_ccb_alloc()`, `pm8001_ccb_free()`, `pm8001_ccb_task_free()`, `pm8001_tag_free()`, `pm8001_find_dev()`, `pm8001_query_task()`, `pm8001_abort_task()`, `pm8001_I_T_nexus_reset()`, `pm8001_open_reject_retry()`, and pm80xx BAR/dump helpers.

## Integration Points

- The dispatch table is consumed by common pm8001 code via `PM8001_CHIP_DISP`, allowing shared code to call chip-specific init, ISR, request, reset, NVMD, and flash operations.
- The inbound/outbound queues are the firmware MPI transport; all normal I/O and management requests flow through `pm8001_mpi_build_cmd()` and responses return through `process_one_iomb()`.
- libsas integration happens in task request builders, task completion callbacks, PHY/port notifications, identify frame handling, and deferred recovery work.
- Sysfs firmware/NVMD handlers in `pm8001_ctl.c` depend on `get_nvmd_req`, `set_nvmd_req`, `fw_flash_update_req`, and `pm8001_get_gsm_dump()` in this file.
- Interrupt setup calls `is_our_interrupt`, `isr`, `interrupt_enable`, and `interrupt_disable` from this dispatch implementation.
- Firmware table offsets and IOMB layouts must match the definitions in `pm8001_hwi.h` and the runtime chip memory map.

## Risks

- Queue index handling is concurrency-sensitive. Inbound queues use per-queue locks, while outbound processing uses the HBA lock; incorrect locking can corrupt PI/CI state or double-complete tasks.
- Many completion handlers index `ccb_info[tag]` from firmware-provided tags; invalid tags would be dangerous unless firmware and tag allocation are trusted.
- Several error paths return early after detecting missing task/dev pointers; some paths may leave CCBs or counters unchanged depending on the specific branch.
- Firmware status-to-libsas translation is large and duplicated across SSP/SATA/SMP paths, making behavioral drift likely when adding new status codes.
- Reset code performs long sequences of BAR shifts and register writes under spin locks with busy waits/delays; timing and hardware-family assumptions are critical.
- The fatal-error work path iterates all CCBs and devices; it assumes partially initialized objects can be safely completed or deregistered.
- NVMD/flash paths rely on completion ordering and context lifetime; response handlers must copy data before completing waiters.
- Some diagnostics and GSM dump code depend on shifting BAR windows and restoring them afterward; failures may leave the window in a non-default state.

## Test and Build Signals

- Build coverage should include the pm8001 driver with `pm8001_8001_dispatch` linked, catching signature drift in dispatch callbacks and packed IOMB structures.
- Hardware initialization signals include successful firmware-ready checks, MPI state transition to initialized, stable queue table programming, and working interrupt delivery.
- I/O validation should cover SSP SCSI commands, SATA/STP commands including NCQ and PIO/DMA variants, SMP requests, task management, abort paths, and queue-full/open-reject recovery.
- Fault testing should cover PHY up/down, broadcast change, link errors, device registration failures, no-device completions, underflow/overflow, abort races, and fatal-controller cleanup.
- Maintenance tests should exercise NVMD reads/writes, firmware flash update chunking, GSM dumps, soft reset, hard reset, MSI-X and non-MSI-X interrupt masking, and queue wrap-around.
- Tracepoint `trace_pm80xx_mpi_build_cmd` and `pm8001_dbg()` categories provide useful runtime instrumentation for command submission and completion debugging.
