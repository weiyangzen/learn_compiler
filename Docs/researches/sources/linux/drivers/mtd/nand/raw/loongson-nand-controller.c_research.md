# Research: sources/linux/drivers/mtd/nand/raw/loongson-nand-controller.c

## Purpose
This file implements a Loongson raw NAND controller driver for several Loongson family chips. It translates raw NAND operations into controller command registers, uses DMA for data transfers, supports SoC-specific address mapping and timing fields, and registers one MTD-backed NAND chip.

## Important APIs/Data Structures
`struct loongson_nand_op` is the parsed operation model: address cycles, offsets, aligned transfer state, command register bits, row-start position, timeout, original length, operation flags, transfer length, and data buffer. `struct loongson_nand_data` stores SoC capabilities: ID-cycle format, status field, operation-scope field, timing cycles, chip-select override, DMA width, optional DMA routing callback, and address-programming callback. `struct loongson_nand_host` owns the NAND chip, controller, match data, regmap, DMA base, DMA channel, and completion.

Controller callbacks are `loongson_nand_exec_op()` and `loongson_nand_attach_chip()`. The NAND operation parser routes ID, status, zero-length, read, write, erase, and random-output sequences to specialized execution helpers.

## Control Flow
Probe loads SoC match data, maps controller registers and the `nand-dma` resource, DMA-maps the resource, initializes the regmap and DMA channel, configures ID cycles, CS/RDY mapping, optional LS2K1000 DMA routing, then initializes the single child NAND chip. Chip init binds the child node, requires an MTD label, sets DMA-oriented options and 16-byte buffer alignment, scans, and registers the MTD.

`exec_op` first validates command sequences in check-only mode. Runtime execution uses `nand_op_parser_exec_op()`. Parsing maps NAND commands to controller bits, copies address cycles, records data buffers and wait timeouts, aligns unaligned reads down to `chip->buf_align`, writes address registers through the SoC callback, programs operation length and area, writes command bits, asserts valid, transfers data through DMA for data operations, and polls `OP_DONE` when a wait instruction was supplied.

## Dependencies
The driver depends on raw NAND operation parsing, MTD, OF child nodes, platform resources, regmap MMIO, DMAEngine, DMA mapping, completions, iopoll, and size constants. It uses only software or no ECC; unsupported ECC engine types are rejected in attach.

## Integration Points
The compatible table selects one of `ls1b_nand_data`, `ls1c_nand_data`, `ls2k0500_nand_data`, or `ls2k1000_nand_data`. The NAND core calls the controller ops, while the SoC data callbacks determine address layout and DMA routing. MTD registration occurs after a successful single-chip scan.

## Risks
Only one NAND child is supported. Subpage writes with unaligned buffers are explicitly rejected. `loongson_nand_read_status_type_exec()` clears the status field before shifting into `op.buf[0]`, which looks suspicious because it may return bits outside the intended status field rather than the field value. `loongson_nand_dma_transfer()` initializes `ret` only after several success-path operations; if the DMA path completes successfully, the returned value depends on `ret` being set by `dma_submit_error()`, which is normally zero but worth preserving carefully. Capacity support is a fixed table of page size and chip size combinations.

## Test/Build Signals
Build coverage should include all four compatible data entries. Runtime tests should cover ID read, status read, reset, erase, page read/write, random read, unaligned read buffering, rejected unaligned writes, capacity-table attach, DMA timeout, and remove cleanup of DMA and MTD state.
