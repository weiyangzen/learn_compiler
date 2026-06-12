# Research: sources/linux/drivers/dma/bestcomm/bcom_gen_bd_rx_task.c

## Purpose
This file embeds the BestComm microcode image for generic buffer-descriptor receive tasks used by the GenBD helper layer.

## Important APIs/data structures
- `u32 bcom_gen_bd_rx_task[]`: static microcode image loaded into BestComm SRAM.
- Header words define magic and descriptor/VAR/INC sizes.
- Payload words provide the microprogram and initial task constants.

## Control flow
- No runtime C path exists in this file.
- `gen_bd.c` loads this image when resetting a receive task, then fills runtime variables like FIFO address, BD ring pointers, max receive size, and initiator routing.

## Dependencies
- BestComm core image loader and SRAM layout conventions.
- Build grouping via `bestcomm-gen-bd-objs`.

## Integration points
- Linked against `gen_bd.c`, which declares `extern u32 bcom_gen_bd_rx_task[]`.
- Supports PSC and other peripheral-specific wrappers built on the generic receive helper.

## Risks
- Correctness depends on helper-side struct overlays matching the image’s expected variable/increment layout.
- Since the image is generated from external hex data, semantic review is limited.

## Test/build signals
- The structured image header is the only built-in validation hook.
- Link success with `gen_bd.c` confirms the symbol is wired into the task helper module.
