# Research: sources/linux/drivers/staging/media/ipu7/ipu7-buttress.c

## Purpose
Implements the IPU7 buttress hardware-management layer: CSE IPC reset and authentication, global interrupt dispatch, subsystem power/frequency control, timestamp synchronization, firmware wakeups, and register setup/restore.

## Important APIs/Data Structures
`struct ipu7_ipc_buttress_msg` describes one CSE IPC command, expected response, response requirement, and command size. Public APIs include IPC reset, powerup/down, secure-mode/authentication checks, frequency reads, authentication reset/run, TSC sync/read/conversion, ISR/threaded ISR, init/exit, restore, CSI port config declaration, and uC wakeups.

## Control Flow
Initialization sets mutexes/completions, fills CSE IPC register offsets and NACK masks, detects secure mode, caches watchdog/ref-clock values, programs PB/buttress interrupts, and retries CSE IPC reset. IPC reset performs a CSR phase handshake with CSE. Authentication sends BOOT_LOAD, waits for security setup and bootloader magic, then sends AUTHENTICATE_RUN and waits for AUTH_DONE. The ISR acknowledges PB and buttress interrupts, dispatches ISYS/PSYS auxiliary ISR callbacks, completes IPC send/receive completions, disables delegated IRQs for threaded handling, and reenables them in the threaded ISR. Powerup/down programs D2D, NDE, clock ownership, workpoint ratios, PS PLL on IPU8, and polls power status.

## Dependencies
Uses CPU matching, bitfield helpers, completions, firmware/DMA/scatterlist interfaces, runtime PM, PCI, local IPU7 bus and buttress register headers.

## Integration Points
`ipu7-bus.c` calls powerup/down from runtime PM. `ipu7-fw-isys.c` wakes IS uC after syscom tokens. `ipu7-boot.c` relies on buttress registers and secure authentication state. ISYS/PSYS auxiliary drivers receive interrupts through `ipu7_auxdrv_data`.

## Risks
CSE IPC and authentication are timeout-sensitive and depend on secure-mode state. IRQ handling reads both PB and buttress status and must avoid dispatching callbacks after auxiliary removal. Power sequencing differs between IPU7, IPU7P5, and IPU8, increasing regression risk.

## Test/Build Signals
Runtime signals include SKU/security logs, successful IPC reset, authentication completion, stable runtime PM transitions, valid TSC sync, and ISYS/PSYS interrupts reaching their handlers. Build validates namespace exports and hardware-version helper availability.
