# Research: sources/linux/drivers/dma/bestcomm/Makefile

## Purpose
This makefile assembles the BestComm DMA subsystem into four logical object groups: core engine/SRAM support, ATA task helpers, FEC task helpers, and general buffer-descriptor task helpers.

## Important APIs/data structures
- `bestcomm-core-objs := bestcomm.o sram.o`
- `bestcomm-ata-objs := ata.o bcom_ata_task.o`
- `bestcomm-fec-objs := fec.o bcom_fec_rx_task.o bcom_fec_tx_task.o`
- `bestcomm-gen-bd-objs := gen_bd.o bcom_gen_bd_rx_task.o bcom_gen_bd_tx_task.o`
- `obj-$(CONFIG_PPC_BESTCOMM...)` lines tie those composite objects to Kconfig symbols.

## Control flow
- When `CONFIG_PPC_BESTCOMM` is enabled, the linker builds `bestcomm-core.o` from the engine and SRAM allocator sources.
- Task-specific configs add composite objects containing both high-level setup code (`ata.c`, `fec.c`, `gen_bd.c`) and their embedded microcode arrays (`bcom_*_task.c`).

## Dependencies
- Kconfig symbols from `bestcomm/Kconfig`.
- GNU kbuild composite object support.
- The microcode object files referenced here are required to satisfy `extern u32 bcom_*_task[]` declarations in the helper C files.

## Integration points
- Encodes the packaging boundary between reusable engine code and task-family implementations.
- Provides the link-time mechanism by which the task initialization helpers gain access to the static microcode images.

## Risks
- If a helper C file references a task image but the composite object definition omits the corresponding `bcom_*_task.c`, the link would fail.
- The structure assumes task helpers are only meaningful when the core engine is present; breaking the Kconfig dependency chain would produce unresolved symbols or dead modules.

## Test/build signals
- The file is entirely build wiring, so successful compilation/linking of the four composite objects is the main signal.
- The one-to-one pairing between helper sources and microcode sources provides a straightforward audit path for missing object linkage.
