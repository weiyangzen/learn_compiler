# Research: sources/linux/drivers/media/pci/cx18/cx18-scb.c

## Purpose
Initializes the cx18 System Control Block (SCB), the shared firmware IPC region used for processor state, mailbox offsets, and interrupt/acknowledge masks between the host CPU and the CX23418 internal processors.

## Important APIs/Data Structures
The file provides `cx18_init_scb(struct cx18 *cx)`. It writes fields in `struct cx18_scb`, especially processor-to-processor mailbox offsets, IRQ values, ACK values, `ipc_offset`, and `epu_state`.

## Control Flow
`cx18_init_scb` selects the SCB memory page, zeroes the reserved SCB area, writes all defined non-ACK and ACK interrupt masks for CPU/APU/HPU/PPU/EPU communication pairs, writes absolute offsets for every mailbox embedded in `struct cx18_scb`, points `ipc_offset` to the CPU state field, and marks the EPU state ready.

## Dependencies
Depends on `cx18-driver.h`, `cx18-io.h`, and `cx18-scb.h`. Uses `cx18_setup_page`, `cx18_memset_io`, and `cx18_writel` to access device memory safely.

## Integration Points
Called during cx18 device/firmware initialization before mailbox commands or MDL acknowledgements are used. Queue code later writes MDL descriptors into the `cpu_mdl` area defined by this SCB layout.

## Risks
The function encodes firmware ABI offsets with `offsetof(struct cx18_scb, ...)`; any structure layout change can break firmware communication. Incorrect interrupt masks can deadlock command/ack paths.

## Test/Build Signals
Build validates the SCB structure fields. Runtime signs of failure include firmware boot hangs, mailbox timeouts, no DMA acknowledgements, or missing processor-ready state.
