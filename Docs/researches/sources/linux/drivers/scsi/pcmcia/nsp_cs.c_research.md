# Research: sources/linux/drivers/scsi/pcmcia/nsp_cs.c

## Purpose
`nsp_cs.c` implements the 16-bit PCMCIA WorkBit NinjaSCSI-3 / NinjaSCSI-32Bi SCSI host adapter driver. It binds to PCMCIA cards, registers a single-command SCSI host, manually drives SCSI phase transitions through IRQs, performs PIO/MMIO FIFO transfers, negotiates SDTR, and handles suspend/resume reset behavior.

## Important APIs/Data Structures
- Module parameters: `nsp_burst_mode` chooses IO8/IO32/MEM32 transfer mode, and `free_ports` optionally releases I/O ports after configuration.
- `nsp_driver_template` binds SCSI callbacks including `queuecommand`, `show_info`, bus/host reset, command private size, and SG limits.
- `nsp_hw_data` stores register bases, MMIO window, IRQ, current command, FIFO count, message buffer, per-target `Sync` state, and PCMCIA glue pointer.
- `struct scsi_pointer` command private state tracks phase, residual pointer, scatterlist position, status, message, and direction.
- `nsp_sync_table_40M` and `nsp_sync_table_20M` translate SDTR period/offset into chip register values.

## Control Flow
PCMCIA probe allocates `scsi_info_t`, records it in the global staging `nsp_data_base`, and calls `nsp_cs_config()`. Configuration loops CIS entries, requests I/O and optional memory windows, maps MMIO, requests IRQ `nspintr`, enables the device, initializes hardware, allocates a SCSI host through `nsp_detect()`, adds it, and scans the bus.

Command flow begins in `nsp_queuecommand_lck()`. The driver rejects a second concurrent command, initializes command private state and residual tracking, maps the first scatterlist element into the private pointer fields, and starts selection with `nsphw_start_selection()`. Selection verifies bus free, arbitrates, asserts SEL/BSY/ATN, starts a timer, and then waits for interrupts to drive the remaining phases.

`nspintr()` is the central state machine. It masks IRQs, reads interrupt status and phase-sense carefully, handles timer and bus-reset interrupts, validates `CurrentSC`, handles reselection, checks selection timeout, then dispatches by SCSI bus phase. Command phase writes the CDB and starts auto command output; data phases call `nsp_pio_read()` or `nsp_pio_write()`; status reads status via ACK; message-out builds IDENTIFY plus optional SDTR; message-in reads messages and updates SDTR status; bus-free after command-complete finishes the command.

Data transfer functions select IO8, IO32, or MEM32 burst mode based on residual alignment, total length, and module parameter. They update SCSI residuals and scatterlist pointers while polling FIFO counters and bus phases. Reset paths reinitialize hardware, clear sync state, assert SCSI reset, and clear interrupts.

## Dependencies
The file depends on PCMCIA APIs, SCSI mid-layer APIs, kernel I/O/delay/interrupt APIs, `nsp_cs.h` register/state definitions, `nsp_io.h` inline I/O helpers, and included `nsp_message.c`. Optional debug builds include `nsp_debug.c`.

## Integration Points
- PCMCIA: `pcmcia_loop_config()`, `pcmcia_request_window()`, `pcmcia_request_irq()`, `pcmcia_enable_device()`, suspend/resume callbacks, and product ID table.
- SCSI: `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `DEF_SCSI_QCMD`, command private data, residual tracking, and error handlers.
- Hardware: direct indexed register access for arbitration, bus control, IRQ phase sense, FIFO counters, sync registers, timer, and term power.

## Risks
- The driver uses a global staging object for attach-to-detect transfer, making simultaneous probe paths delicate.
- Only one active command is supported; unexpected interrupts with `CurrentSC == NULL` reset the bus.
- Several transfer and message paths use polling loops and fixed timeouts while in interrupt context.
- `free_ports` can release I/O regions after configuration, which is unusual and may interact badly with resource tracking.
- SDTR support is basic and always starts with a 20 MB/s request in message-out before adapting to the target response.

## Test/Build Signals
Build requires PCMCIA, SCSI, HAS_IOPORT, and for normal use non-64-bit or COMPILE_TEST per Kconfig. Runtime success is visible through PCMCIA binding, host scan, readable show-info output including burst and SDTR state, IRQ-driven command completion, stable PIO/MMIO transfers, and successful suspend/resume reset. Failures appear as selection timeouts, unexpected bus-free messages, PIO timeouts, or forced bus reset on invalid interrupt state.
