# Research: sources/linux/drivers/dma/bestcomm/bcom_gen_bd_tx_task.c

## Purpose
This file stores the BestComm microcode image for generic buffer-descriptor transmit tasks.

## Important APIs/data structures
- `u32 bcom_gen_bd_tx_task[]`: static microcode payload for `bcom_load_image()`.
- A short header defines task metadata followed by descriptors, variable defaults, and increment defaults.

## Control flow
- The file is data-only.
- `gen_bd.c` loads this image during transmit task reset and then customizes runtime control register, FIFO, BD ring, and initiator settings before enabling the task.

## Dependencies
- BestComm loader/header semantics.
- Linkage from the BestComm GenBD composite object.

## Integration points
- Used by `bcom_gen_bd_tx_reset()` via `extern u32 bcom_gen_bd_tx_task[]`.
- Forms the microcode backend for generic transmit helpers and the PSC transmit convenience wrapper.

## Risks
- As with the other task-image files, behavior is opaque and dependent on precise helper-side layout assumptions.
- Any change to descriptor or variable ordering would have to stay synchronized with the `struct bcom_gen_bd_tx_var` and `struct bcom_gen_bd_tx_inc` overlays in `gen_bd.c`.

## Test/build signals
- Header magic and size metadata provide minimal runtime validation during image load.
- The makefile pairing with `gen_bd.c` is the primary build integration signal.
