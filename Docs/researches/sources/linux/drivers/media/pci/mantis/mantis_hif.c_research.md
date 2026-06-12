# Research: sources/linux/drivers/media/pci/mantis/mantis_hif.c

## Purpose
`mantis_hif.c` implements host-interface memory and I/O access helpers used to communicate with a CAM through the Mantis GPIF/HIF hardware.

## Important APIs/Data Structures
Exports include `mantis_hif_read_mem`, `mantis_hif_write_mem`, `mantis_hif_read_iom`, `mantis_hif_write_iom`, `mantis_hif_init`, and `mantis_hif_exit`. Internal wait helpers `mantis_hif_sbuf_opdone_wait` and `mantis_hif_write_wait` synchronize on CA wait queues and GPIF status bits.

## Control Flow
Read/write helpers program GPIF address/control registers, trigger byte transfers, wait for operation completion or write acknowledgement, and return read data or error status. Init prepares wait queues/work state and configures interrupt routing for HIF use; exit disables the path.

## Dependencies
It depends on `struct mantis_ca`, `struct mantis_pci`, Mantis register definitions, wait queues, workqueues, and interrupt-mask helpers from common code.

## Integration Points
The CA layer calls these helpers for CAM attribute memory and I/O space operations. IRQ0 processing in `mantis_cards.c` wakes HIF waiters and schedules event handling.

## Risks
Timeouts or missed GPIF ACK bits cause CAM access failures. The helpers manipulate shared GPIF registers also touched by stream and DMA code, so ordering with stream routing is important.

## Test/Build Signals
Build validates CA and register dependencies. Runtime signals include successful CAM CIS/attribute reads, no repeated write timeouts, and correct behavior under CAM insertion/removal.
