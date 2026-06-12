# Research: sources/linux/drivers/scsi/pm8001/pm8001_hwi.h

## Purpose

`pm8001_hwi.h` defines the pm8001/SPC hardware-interface ABI used by `pm8001_hwi.c`: inbound and outbound IOMB opcodes, packed request/response payload layouts, hardware event and I/O status codes, MSGU register offsets, scratchpad state bits, configuration-table offsets, reset/BAR-shift register constants, NVMD type encodings, and device-registration status values.

## Important APIs and Data Structures

- Inbound opcode macros define firmware commands such as PHY start/stop, SSP/SMP/SATA I/O, aborts, device registration, firmware flash update, NVMD get/set, local PHY control, event ack, set device state, and SAS reinitialize.
- Outbound opcode macros define firmware responses/events such as hardware event, SSP/SMP/SATA completion, local PHY control response, device registration response, flash update response, general event, abort responses, NVMD responses, and skip entries.
- `struct mpi_msg_hdr` defines the common IOMB header with opcode, category, response queue, buffer count, and valid bit.
- Packed command/response structures include `phy_start_req`, `phy_stop_req`, `reg_dev_req`, `dereg_dev_req`, `dev_reg_resp`, `local_phy_ctl_req/resp`, `hw_event_ack_req`, `ssp_completion_resp`, `sata_completion_resp`, `sata_event_resp`, `ssp_event_resp`, `general_event_resp`, `smp_req`, `smp_completion_resp`, `task_abort_req/resp`, `set_dev_state_req/resp`, `sas_re_initialization_req`, `sata_start_req`, `ssp_ini_tm_start_req`, `ssp_ini_io_start_req`, `fw_flash_Update_req/resp`, `get_nvm_data_req/resp`, and `set_nvm_data_req`.
- SATA FIS helper structures include `set_dev_bits_fis` and `pio_setup_fis`.
- Hardware event macros define PHY, port, broadcast, link-error, reset, and async-event notifications.
- I/O status macros define the firmware completion/status namespace consumed by SSP/SATA/SMP completion handlers.
- MSGU, scratchpad, main configuration table, general status table, reset, GSM, GPIO, and BAR-shift constants define MMIO offsets used during init, interrupt handling, reset, and forensic dumps.

## Control Flow

This header has no executable control flow, but it directly drives `pm8001_hwi.c` dispatch and decoding. Request builders fill packed structures from this header and submit them with the corresponding `OPC_INB_*` opcode. `process_one_iomb()` reads `struct mpi_msg_hdr`, extracts an `OPC_OUB_*` opcode, casts the payload to the matching response structure, and routes it to the relevant completion or event handler. Initialization and reset code uses the register and table offsets to read scratchpads, program MPI tables, shift BAR windows, and toggle reset bits.

## Dependencies

- Includes `linux/types.h` for fixed-width kernel integer types.
- Includes `scsi/libsas.h` for SAS identify frames, FIS structures, and protocol constants embedded in IOMB payloads.
- Depends on packing/alignment attributes to preserve firmware ABI layout.
- Used directly by `pm8001_hwi.c`; status and opcode macros are also relevant to any file that interprets pm8001 firmware responses.

## Integration Points

- `pm8001_hwi.c` request builders and response handlers depend on every packed layout matching firmware expectations exactly.
- `pm8001_ctl.c` firmware-update status text includes flash status codes defined in this header through included dependencies.
- Main configuration and general status table offsets are used to fill `pm8001_hba_info` tables and to expose MPI state counters through sysfs.
- NVMD and flash update structures integrate sysfs maintenance requests with firmware mailbox commands.
- Hardware event constants integrate firmware PHY/port events with libsas notifications.
- Register offsets integrate with the driver's MMIO wrapper functions and PCI BAR mapping model.

## Risks

- Packed structure changes are ABI changes. Field reordering, size changes, or alignment changes can break firmware communication.
- Several macros encode overlapping or duplicated numeric values, such as status definitions and repeated base-address constants; maintenance must avoid accidental semantic changes.
- `IO_FATAL_ERROR` is outside the sequential generic error range and is also used as a deferred work handler code in `pm8001_hwi.c`; consumers must not treat all `IO_*` values as dense table indexes.
- IOMB header bit fields are manually encoded and decoded in C; any mismatch between masks/shifts and firmware format can route completions incorrectly.
- Register offsets are chip-specific. Reusing them for newer chip families without dispatch separation can corrupt MMIO accesses.
- Endianness is explicit in structure fields, so request builders and handlers must consistently use `cpu_to_le32()`, `le32_to_cpu()`, and related helpers.

## Test and Build Signals

- Build coverage catches missing structure names and opcode/status constants used by `pm8001_hwi.c`.
- ABI confidence comes from successful hardware initialization, correct IOMB command submission, and correctly decoded outbound responses on real pm8001/SPC hardware.
- Runtime validation should exercise every major opcode family: PHY start/stop/control, device register/deregister, SSP/SMP/SATA I/O, task abort, NVMD, flash update, and SAS reinitialize.
- Fault-injection or hardware error tests should verify that hardware event constants and I/O status codes map to the expected libsas events and task statuses.
- Static review should confirm packed structure sizes remain compatible with 64-byte or 128-byte IOMB limits used by the queue code.
