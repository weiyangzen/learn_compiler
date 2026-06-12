# Research: sources/linux/drivers/dma/bestcomm/bcom_fec_rx_task.c

## Purpose
This file contains the BestComm microcode image for FEC receive operations, packaged as a static word array for SRAM loading by the FEC helper driver.

## Important APIs/data structures
- `u32 bcom_fec_rx_task[]`: task image consumed by `bcom_load_image()`.
- Header words describe magic, descriptor count, variable count, increment count, and first variable offset.
- The remaining array contains task descriptors plus initial VAR and INC entries for the receive microcode.

## Control flow
- No runtime code exists here.
- The FEC helper’s reset path calls `bcom_load_image(tsk->tasknum, bcom_fec_rx_task)` to install this image into the selected BestComm task slot before patching runtime variables like FIFO and BD addresses.

## Dependencies
- BestComm image loader semantics from the core engine.
- Build inclusion through `bestcomm-fec-objs` in the adjacent makefile.

## Integration points
- Binds directly to `extern u32 bcom_fec_rx_task[]` in `fec.c`.
- Supplies the executable task body that the helper-side `struct bcom_fec_rx_var` and `struct bcom_fec_rx_inc` definitions are meant to overlay.

## Risks
- As opaque microcode, behavioral issues are not visible through normal C review.
- Helper code assumes the image layout aligns with the documented VAR/INC expectations; a mismatch would silently break receive DMA setup.
- Since receive tasks interact with hardware FIFOs and buffer descriptors, corruption in this image would likely surface as dropped or malformed packets.

## Test/build signals
- The header magic/size format is the primary loader validation signal.
- Successful link with `fec.c` is required because the helper file references this symbol directly.
