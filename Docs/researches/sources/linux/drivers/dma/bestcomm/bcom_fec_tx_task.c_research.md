# Research: sources/linux/drivers/dma/bestcomm/bcom_fec_tx_task.c

## Purpose
This file provides the embedded BestComm microcode image for FEC transmit operations on MPC52xx platforms.

## Important APIs/data structures
- `u32 bcom_fec_tx_task[]`: SRAM-loadable task image used by the FEC transmit helper.
- Header metadata encodes the magic, descriptor size, variable size, increment size, and initial variable index.
- Descriptor/VAR/INC payload words define the transmit-side microprogram and its initial constants.

## Control flow
- There is no executable C logic.
- `fec.c` loads this image during `bcom_fec_tx_reset()`, then patches runtime fields including FIFO address, BD ring pointers, and a self-modified DRD physical address.

## Dependencies
- BestComm image loading conventions established by the core engine.
- Link-time inclusion with `fec.c` through the BestComm FEC composite object.

## Integration points
- Satisfies the `extern u32 bcom_fec_tx_task[]` symbol in `fec.c`.
- The helper code’s `self_modified_drd()` logic is tightly coupled to the descriptor layout of this task image.

## Risks
- The helper scans descriptor words from the end of the image to find a specific DRD; changes to this image can break that fragile assumption.
- Microcode remains opaque and hard to verify from C alone.
- A malformed image would affect packet transmit DMA semantics without any compile-time detection.

## Test/build signals
- Loader-side magic validation is the main runtime structural check.
- The existence of the symbol is necessary for the FEC transmit helper to build and initialize.
