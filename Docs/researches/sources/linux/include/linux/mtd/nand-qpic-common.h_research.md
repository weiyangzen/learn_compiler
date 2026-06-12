# Research: sources/linux/include/linux/mtd/nand-qpic-common.h

## Purpose
Collects Qualcomm QPIC NAND controller register offsets, bitfields, BAM/DMA descriptor constants, helper structures, and common operation prototypes shared by QPIC raw NAND and SPI-NAND style drivers.

## Important APIs/data structures
The header defines register offsets such as command, address, status, buffer, ECC, execution, read-location, and BAM registers; NANDc opcodes; ECC, erase/program/read status bits; and helper masks. Data structures include `struct bam_transaction`, `struct qpic_ecc`, `struct qpic_nand_controller`, `struct qpic_op`, `struct qpic_snand_op`, and related descriptor/list fields. APIs include `qpic_bam_*` allocation/cleanup helpers, descriptor preparation, NANDC register read/write helpers, config helpers, command execution, and ECC stats helpers.

Local declaration scan: 130 macros, 30 struct declarations, 1 enum declarations. Notable declarations include structs `bam_transaction`, `bam_cmd_element`, `scatterlist`, `scatterlist`, `dma_async_tx_descriptor`, `dma_async_tx_descriptor`; enums `dma_data_direction`.

## Control flow
Controller code builds QPIC register writes and BAM command/data descriptor lists, submits them to DMA, waits for command completion, reads status/ECC results, and clears/free descriptors between operations.

## Dependencies
Includes DMA engine, scatterlist, completion, `linux/mtd/mtd.h`, and `linux/mtd/rawnand.h`; it also depends on Qualcomm BAM DMA conventions and NAND core data structures. Direct include scan: none.

## Integration points
Shared by Qualcomm QPIC NAND drivers to avoid duplicating register definitions and BAM transaction handling while exposing devices through raw NAND or related MTD paths.

## Risks
DMA descriptor order, register command sequencing, and ECC layout are tightly coupled to hardware. Status masks and read-location fields must match page/OOB geometry. Mismanaging BAM descriptors can leak mappings or corrupt transfers.

## Test/build signals
Build signals include QPIC NAND controller drivers with DMA/BAM support. Runtime signals include chip detection, descriptor submission completion, ECC stats updates, and correct erase/program/read status handling.
