# Research: sources/linux/drivers/media/pci/mantis/mantis_ca.c

## Purpose
Implements the Mantis Common Interface conditional-access adapter support using the DVB EN50221 CA API and the Mantis host interface.

## Important APIs/Data Structures
Exports `mantis_ca_init` and `mantis_ca_exit`. Static EN50221 callbacks include attribute-memory read/write, CAM control read/write, slot reset/shutdown, TS enable, and slot status polling. Uses `struct mantis_ca`, `struct mantis_pci`, `struct dvb_ca_en50221`, wait queues, CA locks, and slot state.

## Control Flow
Read/write callbacks validate slot 0 and delegate to `mantis_hif_*` memory or I/O functions. Reset toggles the PCMCIA reset register and signals CAM ready. Init allocates CA state, attaches it to `mantis`, fills EN50221 callbacks, initializes mutex/wait queues, registers the CA device, and starts the event manager. Exit stops the event manager, releases the EN50221 device, and frees CA state.

## Dependencies
Depends on DVB CA EN50221, Mantis link/HIF/register helpers, memory allocation, wait queues, mutexes, and module export support.

## Integration Points
Built into `mantis_core.o`. IRQ code in Hopper/Mantis paths wakes CA HIF wait queues and schedules CA event work stored in `mantis_ca`.

## Risks
Only slot 0 is supported; callers must reject other slots. Init error paths must not leave `mantis->mantis_ca` pointing at freed memory. Register reset timing is fixed and hardware-sensitive.

## Test/Build Signals
Build should verify exported symbols and EN50221 callback signatures. Runtime signals include CA device registration, CAM insertion detection, attribute/control reads, reset behavior, and clean release.
