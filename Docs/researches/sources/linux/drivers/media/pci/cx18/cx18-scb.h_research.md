# Research: sources/linux/drivers/media/pci/cx18/cx18-scb.h

## Purpose
Defines the cx18 System Control Block layout and constants used by host and firmware for boot-time location data, inter-processor communication, mailboxes, semaphores, MDL acknowledgements, and firmware-visible MDL entries.

## Important APIs/Data Structures
Important definitions include IRQ bit masks for CPU/APU/HPU/PPU/EPU communication, `SCB_OFFSET`, `SCB_RESERVED_SIZE`, `struct cx18_mdl_ent`, and `struct cx18_scb`. The only declared function is `cx18_init_scb`.

## Control Flow
This header has no runtime flow itself, but its field order drives `cx18_init_scb` and all firmware offset calculations. The flexible `cpu_mdl[]` tail stores stream MDL entries after fixed mailbox and acknowledgement regions.

## Dependencies
Includes `cx18-mailbox.h` for mailbox and MDL acknowledgement structures and relies on cx18 constants such as `CX18_MAX_STREAMS` and `CX18_MAX_MDL_ACKS`.

## Integration Points
Shared by SCB initialization, queue allocation/loading, stream startup, and firmware mailbox code. It is the ABI bridge between Linux driver memory writes and CX23418 firmware expectations.

## Risks
Structure packing, field order, and reserved space size are firmware-sensitive. Adding fields before `cpu_mdl[]` can reduce available MDL space and make `cx18_stream_alloc` reject buffer configurations.

## Test/Build Signals
Compile failures expose missing constants or mailbox type drift. Runtime validation comes from successful firmware boot, mailbox command execution, MDL queueing, and capture interrupts.
