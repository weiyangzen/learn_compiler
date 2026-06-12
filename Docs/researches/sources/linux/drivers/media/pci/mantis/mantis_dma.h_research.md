# Research: sources/linux/drivers/media/pci/mantis/mantis_dma.h

## Purpose
`mantis_dma.h` declares the DMA lifecycle and transfer callbacks for the Mantis bridge.

## Important APIs/Data Structures
The API surface is `mantis_dma_init`, `mantis_dma_exit`, `mantis_dma_start`, `mantis_dma_stop`, and `mantis_dma_xfer`. All functions operate on `struct mantis_pci`, whose buffer, RISC, workqueue, and demux members are defined in `mantis_common.h`.

## Control Flow
The header establishes the expected sequence: initialize coherent buffers, start DMA when the first DVB feed begins, process RISC-completed blocks through `mantis_dma_xfer`, stop DMA after the final feed, and free buffers on driver teardown.

## Dependencies
It depends on the forward-declared/visible `struct mantis_pci` from common Mantis headers and on workqueue types for `mantis_dma_xfer` in C users.

## Integration Points
`mantis_dvb.c` calls start/stop and installs `mantis_dma_xfer` as the bottom-half work handler. `mantis_cards.c` queues the work on RISC interrupts. `mantis_pci_probe` calls init and removal calls exit.

## Risks
The header does not encode ordering constraints; callers must avoid starting before successful init or freeing while work is active.

## Test/Build Signals
Compile-time signal is successful linkage of all declared functions from `mantis_dma.c`. Runtime signal is DVB feed transitions correctly starting and stopping DMA without use-after-free of work or buffers.
