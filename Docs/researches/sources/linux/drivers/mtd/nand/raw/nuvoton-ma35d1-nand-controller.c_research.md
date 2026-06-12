# Research: sources/linux/drivers/mtd/nand/raw/nuvoton-ma35d1-nand-controller.c

## Purpose

`nuvoton-ma35d1-nand-controller.c` implements a raw NAND controller driver for the Nuvoton MA35D1 NAND Flash Interface. It supports device-tree-described chips, MMIO command/address/data operations, DMA-backed full-page transfers, hardware BCH ECC for 2K/4K/8K pages, OOB layout management, interrupt-driven DMA completion, and MTD registration for up to two chip selects.

## Important APIs/Data Structures

- `struct ma35_nand_info` stores the shared controller, device, MMIO registers, IRQ, clock, DMA completion, chip list, temporary buffer, and assigned chip-select bitmap.
- `struct ma35_nand_chip` embeds `nand_chip` plus per-chip select information and ECC status grouping.
- `ma35_nfc_ops` provides `.attach_chip = ma35_nand_attach_chip` and `.exec_op = ma35_nfc_exec_op`.
- Hardware ECC callbacks include `ma35_nand_write_page_hwecc()`, `ma35_nand_write_subpage_hwecc()`, `ma35_nand_read_page_hwecc()`, `ma35_nand_read_subpage_hwecc()`, and `ma35_nand_read_oob_hwecc()`.
- `ma35_nfi_ecc_check()` and `ma35_nfi_correct()` interpret BCH status/data/address registers and fix data or redundant-area bytes.
- `ma35_ooblayout_ops` reserves ECC bytes at the end of OOB and free bytes after the bad-block marker.

## Control Flow

Probe allocates controller state, initializes the NAND controller, maps MMIO registers, enables the `nand_gate` clock, requests the IRQ, resets/enables the NFI block, disables write protect, and iterates child nodes. Each child node supplies one or more `reg` chip selects; duplicate or out-of-range selects are rejected. The driver scans each chip with the declared select count and registers its MTD device.

The `exec_op` path enables the selected target, then writes command opcodes to `NANDCMD`, address bytes to `NANDADDR` with `ENDADDR` on the final byte, performs data transfers with `ma35_nand_do_read()` or `ma35_nand_do_write()`, and polls the ready/busy interrupt bit for wait instructions. Full-page transfers use DMA, wait for IRQ completion, and then unmap the buffer; smaller transfers use byte PIO.

Attach rejects 16-bit bus width, programs page-size bits, and, for on-host ECC, enables DMA/subpage read behavior, installs ECC callbacks, adjusts BBT placement away from unprotected OOB, and initializes BCH parity sizing for strengths 8, 12, or 24.

## Dependencies

The driver depends on platform-device and OF child-node helpers, clocks, IRQs, completions, DMA mapping, MMIO accessors, MTD/raw NAND core APIs, and kernel bitfield helpers. It integrates with `nand_scan()`, `mtd_device_register()`, `nand_cleanup()`, and raw NAND operation parsing.

## Integration Points

Device tree must expose `compatible = "nuvoton,ma35d1-nand-controller"`, one MMIO resource, an IRQ, the `nand_gate` clock, and child chip nodes with `reg` chip selects. The raw NAND core calls the driver's `exec_op` and attach hooks during scanning and I/O. MTD consumes the driver's OOB layout and ECC statistics, while the IRQ handler completes DMA transactions.

## Risks

Only 8-bit bus width and 2K/4K/8K pages are supported. BCH strength is limited to 8, 12, or 24; other ECC requirements fail attach. DMA completion has a one-second timeout, and ECC correction must update both main data and redundant-area bytes using hardware-provided addresses; address interpretation bugs would silently corrupt correction. OOB/BBT placement is constrained because the driver notes OOB is not fully protected. Probe calls `clk_disable(nand->clk)` on chip-init failure even though the clock was acquired with managed enable semantics, which is a cleanup detail worth validating in build/runtime tests.

## Test/Build Signals

Build signals include successful platform-driver compilation and OF match table registration. Runtime signals include probe success with clock and IRQ resources, `nand_scan()` success for each child chip, correct rejection of unsupported page sizes or ECC strengths, DMA interrupt completion without timeouts during full-page I/O, `mtd->ecc_stats` updates on corrected/uncorrectable reads, and clean MTD unregister on remove.
