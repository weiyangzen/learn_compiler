# Research: sources/linux/drivers/scsi/pcmcia/nsp_cs.h

## Purpose
`nsp_cs.h` defines the register map, SCSI bus phase constants, state structures, prototypes, and transfer-mode enums for the 16-bit PCMCIA NinjaSCSI driver.

## Important APIs/Data Structures
- Register offsets and bit masks cover base registers (`IRQCONTROL`, `IRQSTATUS`, `IFSELECT`, `FIFOSTATUS`) and indexed registers (`SCSIBUSCTRL`, `SCSIBUSMON`, `TRANSFERMODE`, `SYNCREG`, `ACKWIDTH`, and others).
- Bus monitor and phase macros define canonical phase values used by the IRQ state machine.
- `scsi_info_t` links a `pcmcia_device`, `Scsi_Host`, and suspend stop flag.
- `sync_data` tracks per-target SDTR negotiation state, period, offset, sync register, and ACK width.
- `nsp_hw_data` holds per-host hardware state, current command, FIFO counter, message buffer, sync table array, info string, lock, and PCMCIA glue pointer.
- `_scsi_phase`, `_data_in_out`, and `_burst_mode` enumerate command-private phase, direction, and burst-mode values.
- `BUFFER_ADDR()` maps the current scatterlist entry into a CPU pointer for PIO/MMIO transfers.

## Control Flow
The header itself has no runtime flow. It defines the states consumed by `nsp_cs.c`: queueing initializes `_scsi_phase`, interrupts switch on phase and bus-phase macros, transfer mode selection uses `_burst_mode`, and reset/suspend paths reset `sync_data` entries.

## Dependencies
The header assumes Linux SCSI, PCMCIA, scatterlist, and bit macros are visible from the including source. It also references `nsp_priv()` from `nsp_cs.c` through `BUFFER_ADDR()`.

## Integration Points
`nsp_cs.c`, `nsp_io.h`, `nsp_message.c`, and optional `nsp_debug.c` all rely on this header for consistent register and state names. The SCSI mid-layer integration is represented by `struct scsi_cmnd`, `struct Scsi_Host`, command phases, and SG access.

## Risks
- Many read/write register offsets alias the same address with different semantics; incorrect access can acknowledge interrupts or corrupt control state.
- The header uses legacy comments that suggest redefining `static`/`inline` for debugging; those are commented out but dangerous if revived.
- `BUFFER_ADDR()` assumes the command private `buffer` field is valid before use.
- `N_TARGET` and initiator ID are fixed for 8-target narrow SCSI.

## Test/Build Signals
Build success indicates all declarations match `nsp_cs.c` and helper includes. Runtime validation is indirect through correct phase decoding, FIFO transfer behavior, SDTR show-info output, and stable reset handling.
