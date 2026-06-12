# Research: sources/linux/drivers/mtd/nand/raw/cafe_nand.c

## Purpose

This file implements a PCI raw NAND driver for the OLPC CAFÉ controller, also known as the Marvell 88ALP01 NAND controller. It provides legacy NAND command functions, optional DMA-backed data buffering, Reed-Solomon based hardware ECC handling, CAFÉ-specific bad-block table placement, PCI probe/remove, and resume reinitialization.

## Important APIs/Data Structures

- `struct cafe_priv` is the private controller/chip state: embedded `nand_chip`, PCI device, MMIO base, Reed-Solomon decoder, cached control registers, transfer counters, current page, DMA state, coherent DMA buffer, and DMA address.
- Module parameters include `usedma`, `skipbbt`, `debug`, `regdebug`, `checkecc`, and three optional timing register values.
- Legacy NAND callbacks include `cafe_nand_cmdfunc`, `cafe_device_ready`, `cafe_read_byte`, `cafe_read_buf`, `cafe_write_buf`, and `cafe_select_chip`.
- ECC callbacks include `cafe_nand_read_page`, `cafe_nand_write_page_lowlevel`, `cafe_nand_write_oob`, and `cafe_nand_read_oob`.
- `cafe_ooblayout_ops` describes ECC bytes first and free OOB after `chip->ecc.total`.
- CAFÉ BBT descriptors provide separate 512-byte and 2048-byte page patterns and mirror patterns.

## Control Flow

`cafe_nand_probe` verifies the PCI class, enables the PCI device, maps BAR0, initializes a non-canonical Reed-Solomon codec, installs legacy NAND operation callbacks, configures optional flash-based BBT behavior, obtains or defaults timing registers, resets the controller, requests the shared IRQ, enables clocks and global NAND interrupts, disables DMA for identification, then calls `nand_scan` for up to two chip selects. During attach, `cafe_nand_attach_chip` allocates a 2112-byte coherent DMA buffer, writes its DMA address into controller registers, restores the configured DMA mode, configures RS ECC mode, selects page-size-specific BBT descriptors, sets on-host interleaved ECC parameters, and installs ECC callbacks.

Commands are serialized through `cafe_nand_cmdfunc`. It writes address registers, prepares control bits for reads/writes, delays paired commands like `SEQIN`/`PAGEPROG` and `ERASE1`/`ERASE2`, optionally starts controller DMA, writes the command register, polls for command or DMA completion IRQ bits, clears completion bits, and waits for NAND ready for commands that need it. Buffer helpers either copy to/from the coherent DMA buffer or the controller PIO data windows.

ECC reads call `nand_read_page_op`, read OOB, inspect the controller ECC result, collect syndrome registers, run `decode_rs16`, and patch data/OOB bytes according to CAFÉ's 12-bit symbol mapping. Writes program data/OOB and set a control bit that causes the controller to autogenerate ECC before finalizing the page program.

## Dependencies

The file depends on the PCI subsystem, raw NAND legacy callback API, MTD partition parsing, coherent DMA allocation, Linux Reed-Solomon library, interrupt handling, MMIO accessors, and CAFÉ-specific PCI IDs/registers. Partition parsing tries `cmdlinepart` and `RedBoot`.

## Integration Points

- Registers as a PCI driver named `CAFÉ NAND` for `PCI_DEVICE_ID_MARVELL_88ALP01_NAND`.
- Uses `nand_scan`, `mtd_device_parse_register`, and `mtd_device_unregister` for MTD lifecycle.
- Supplies `nand_controller_ops` for attach/detach but relies heavily on legacy NAND callbacks rather than the newer `exec_op` path.
- Integrates suspend/resume through `DEFINE_SIMPLE_DEV_PM_OPS`, with resume restoring reset, timings, DMA address, clock/global control, and IRQ masks.
- BBT integration is customized with CAFÉ-specific descriptors unless `skipbbt` disables scanning.

## Risks

- The driver mixes legacy command callbacks with polling and IRQ clearing; command completion relies on magic IRQ bits and long busy loops.
- ECC correction contains delicate 12-bit symbol-to-byte/OOB mapping; incorrect page geometry assumptions can miscorrect data or OOB.
- `cafe_nand_remove` frees the coherent DMA buffer after `nand_cleanup`, while detach also frees it, so lifecycle coupling should be checked if NAND core detach behavior changes.
- Only 512-byte and 2048-byte page writesizes are accepted; unexpected NAND geometries fail attach.
- Module parameters can force conservative or user-specified timings and disable BBT scanning, which may hide board-specific problems.

## Test/Build Signals

- Build coverage needs PCI, raw NAND, MTD partitions, DMA mapping, and Reed-Solomon support.
- Probe success requires PCI class `PCI_CLASS_MEMORY_FLASH`, BAR mapping, Reed-Solomon codec allocation, IRQ request, controller reset/clock setup, NAND scan, and partition/MTD registration.
- Runtime test signals include successful READID/STATUS via legacy command function, page read/write with ECC correction counters, OOB reads/writes, BBT creation/discovery, DMA and non-DMA operation, and resume after power management.
- Diagnostic messages are gated by `debug` and `regdebug`, with ECC failures incrementing `mtd->ecc_stats.failed`.
