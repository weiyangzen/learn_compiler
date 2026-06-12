# Research: sources/linux/drivers/scsi/pm8001/pm80xx_hwi.c

## Purpose

`pm80xx_hwi.c` is the SPCv/ve PM80xx hardware interface implementation for the `pm8001` SAS/SATA host adapter driver. It initializes firmware-facing MPI tables, manages inbound and outbound queues, builds MPI request IOMBs for SSP/SMP/SATA/PHY/device operations, processes outbound completions and hardware events, handles interrupt vectors, performs reset/uninit flows, exposes fatal and non-fatal forensic dumps, and publishes the `pm8001_80xx_dispatch` method table used by the rest of the driver.

## Important APIs and Data Structures

- `pm8001_80xx_dispatch` is the integration surface for chip operations: init, reset, ISR, queue processing, request builders, PHY operations, device registration, NVMD/flash helpers, fatal error checks, and hardware event acknowledgement.
- `pm80xx_chip_init()` checks firmware readiness, discovers MPI table addresses from scratchpad/config space, initializes queue table defaults, reads existing table state, writes host queue/event-log configuration, and asks firmware to initialize MPI.
- `pm80xx_chip_post_init()` sends SAS protocol timer configuration and handles encryption status/update logic.
- `pm80xx_chip_soft_rst()`, `pm80xx_hw_chip_rst()`, and `mpi_uninit_check()` coordinate firmware table teardown, soft reset register writes, and readiness checks.
- `process_oq()` consumes outbound queue entries under `outbound_queue_table.oq_lock`; `process_one_iomb()` decodes outbound opcode values and dispatches to completion, event, and response handlers.
- Request builders include `pm80xx_chip_smp_req()`, `pm80xx_chip_ssp_io_req()`, `pm80xx_chip_sata_req()`, `pm80xx_chip_phy_start_req()`, `pm80xx_chip_phy_stop_req()`, `pm80xx_chip_reg_dev_req()`, and `pm80xx_chip_phy_ctl_req()`.
- Completion handlers include `mpi_ssp_completion()`, `mpi_sata_completion()`, `mpi_smp_completion()`, plus SSP/SATA event variants. They update `struct sas_task`, `struct task_status_struct`, CCB ownership, device running request counters, and libsas/libata-visible status.
- Hardware event handlers include `mpi_hw_event()`, `hw_event_sas_phy_up()`, `hw_event_sata_phy_up()`, `hw_event_phy_down()`, and `hw_event_port_recover()`. They update `pm8001_phy`, `pm8001_port`, SAS identify frames, link state, and notify libsas.
- Forensic sysfs helpers `pm80xx_get_fatal_dump()` and `pm80xx_get_non_fatal_dump()` coordinate firmware dump tables, DMA memory, BAR window shifting, accumulated-length tracking, and text formatting into sysfs buffers.

## Control Flow

Initialization starts in `pm80xx_chip_init()`: firmware readiness is polled through scratchpad registers, MPI table bases are derived from `MSGU_SCRATCH_PAD_0`, the main config signature is validated, queue/table state is read, defaults are installed, queue descriptors are written back, and `mpi_init_check()` rings the inbound doorbell and waits for `GST_MPI_STATE_INIT`. Post-init then programs the SAS protocol timer page and may inspect or update encryption state.

Request issue paths receive a prepared `pm8001_ccb_info` and convert libsas tasks into PM80xx MPI payloads. SSP and SATA builders select normal or encryption opcodes, translate DMA direction through `data_dir_flags`, populate device/tag/data length fields, lay out direct or PRD-backed scatter-gather addresses, handle single-segment 4G boundary crossings by falling back to a PRD, and call `pm8001_mpi_build_cmd()`. SMP maps request and response scatterlists and chooses direct or indirect mode based on frame length.

Interrupt handling enters `pm80xx_chip_isr()`, disables the vector, calls `process_oq()`, then reenables the vector. `process_oq()` first checks the fatal-error vector for firmware fatal state or non-fatal scratchpad reports, then repeatedly consumes outbound messages, dispatches each through `process_one_iomb()`, and frees queue entries. Completion handlers convert firmware status/event codes into libsas task result fields, clear pending task flags, free CCBs, decrement running request counters, and call completion paths.

Hardware event flow decodes packed port/PHY/event fields from `struct hw_event_resp`. PHY-up paths fill identify data and call `sas_notify_phy_event(PHYE_OOB_DONE)`. PHY-down/error/reset/broadcast paths update port and PHY state, send firmware acknowledgements where needed, and notify libsas port or PHY events. Fatal firmware state sets `controller_fatal_error`, emits a uevent, and routes `IO_FATAL_ERROR` to the common event handler.

## Dependencies

- Includes local driver headers `pm8001_sas.h`, `pm80xx_hwi.h`, `pm8001_chips.h`, `pm8001_ctl.h`, and `pm80xx_tracepoints.h`.
- Relies on common PM8001 helpers such as `pm8001_cr32()`, `pm8001_cw32()`, `pm8001_mr32()`, `pm8001_mw32()`, `pm8001_mpi_build_cmd()`, queue consume/free helpers, CCB/tag alloc/free helpers, SG construction, NVMD/flash/device-state functions, and common response handlers.
- Uses Linux kernel libsas/libata/SCSI types and callbacks: `sas_task`, `domain_device`, `task_status_struct`, `sas_notify_phy_event()`, `sas_notify_port_event()`, `sas_phy_disconnected()`, `sas_ssp_task_response()`, ATA queued command data, scatterlist DMA mapping, spinlocks, completions, jiffies, sleep/delay routines, and kobject uevents.
- Uses tracepoints declared in `pm80xx_tracepoints.h`, currently issuing `trace_pm80xx_request_issue()` in the SATA request path.
- Depends on constants and packed MPI payload layouts from `pm80xx_hwi.h`.

## Integration Points

- The dispatch table at file end binds this PM80xx implementation into the chip abstraction used by upper `pm8001` driver code.
- Outbound firmware responses integrate with common `pm8001` response helpers for registration, deregistration, aborts, local PHY control, NVMD, flash, general events, and device state responses.
- Libsas integration occurs through task status updates, `task_done()`, PHY/port notifications, frame receive buffers, attached SAS address updates, and local PHY state changes.
- Libata integration appears through SATA FIS construction, NCQ tag handling, ATA task response buffers, and error paths that deliberately trigger libata recovery behavior.
- Sysfs-facing forensic dump functions depend on `Scsi_Host` to `sas_ha_struct` to `pm8001_hba_info` conversion and emit textual dump chunks to the supplied page buffer.
- Kernel userspace notification is provided by `pm80xx_fatal_error_uevent_emit()` with driver, HBA number, event type, and reporter fields.

## Risks

- Many paths parse and construct packed firmware ABI payloads manually; wrong bit fields, endianness, or offsets can corrupt requests or mis-handle completions.
- Forensic dump formatting repeatedly appends to a sysfs page buffer; the code assumes firmware lengths and `SYSFS_OFFSET` chunking keep output bounded.
- Interrupt and completion paths modify task state, CCB lifetime, and queue locks with several early returns and temporary unlock/relock sequences; missed decrements or frees can leak requests or complete tasks incorrectly.
- Fatal error detection is chip-specific and tied to scratchpad bit interpretations; unsupported chips intentionally return no fatal error from `pm80xx_fatal_errors()`.
- Encryption request handling is limited to selected SAS and SATA opcodes and hard-codes XTS-related fields; unsupported commands silently use normal I/O.
- Some response handlers are placeholders that only log "addition functionality", so related firmware responses are not fully acted on in this file.

## Test/Build Signals

- Build coverage should compile this file with the PM8001 SCSI driver and validate packed structure use, tracepoint inclusion, and dispatch table linkage.
- Runtime init signals include firmware scratchpad readiness logs, valid `"PMCS"` main config signature, successful MPI init, and queue table debug output.
- I/O smoke signals include SSP/SATA/SMP request issue and completion without CCB leaks, correct task status propagation, and no queue lock warnings.
- Hardware event signals include PHY up/down notifications reaching libsas, correct attached address/frame data, and port reset completion behavior.
- Error-path signals include fatal uevent emission, non-fatal scratchpad clearing, sysfs fatal/non-fatal dump reads, reset/uninit success, and controlled behavior when firmware doorbells or dump handshakes time out.
