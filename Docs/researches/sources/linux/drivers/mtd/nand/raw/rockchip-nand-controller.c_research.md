# Research: sources/linux/drivers/mtd/nand/raw/rockchip-nand-controller.c

## Purpose

`rockchip-nand-controller.c` implements the Rockchip NAND Flash Controller for multiple NFC generations. It supports raw NAND `exec_op` command access, SDR timing setup, DMA-backed hardware ECC page IO, raw page/OOB conversion between NAND and controller layouts, boot-ROM-specific OOB/ECC handling, variant register maps, clocks, interrupts, and child NAND registration from device tree.

## Important APIs/Data Structures

- `struct nfc_cfg` describes per-generation register offsets, supported ECC strengths/config values, and BCH status bit layout.
- `struct rk_nfc` stores controller-wide state: raw NAND controller, variant config, clocks, registers, selected bank, current ECC/timing, completion, chip list, page/OOB DMA buffers, and assigned chip-selects.
- `struct rk_nfc_nand_chip` embeds a NAND chip and stores boot-block count, metadata size, boot ECC strength, timing, and chip-select array.
- `rk_nfc_op_parser` and `rk_nfc_cmd()` implement generic raw NAND command/address/data/wait operations through bank command/address/data registers.
- `rk_nfc_read_page_hwecc()` and `rk_nfc_write_page_hwecc()` run DMA page transfers with ECC and populate/copy the controller's sys-data OOB words.
- `rk_nfc_read_page_raw()` and `rk_nfc_write_page_raw()` convert between MTD OOB layout and the controller's per-step data/sys/ECC layout.

## Control Flow

Probe allocates the controller, initializes the NAND controller ops, reads variant data from the OF match, maps registers, obtains optional `nfc` and required `ahb` clocks, enables clocks, requests the IRQ, and initializes all child NAND chips. Each child parses one or more `reg` chip-selects, sets controller data, defaults to on-host ECC, requires an MTD label, installs the OOB layout, initializes hardware, scans the NAND device, reads optional boot-medium properties, registers MTD, and links into the chip list.

During `exec_op`, the selected chip is activated, timing/ECC are updated if needed, and the parser issues command/address/data operations through the selected bank registers. Hardware ECC page reads/writes begin normal NAND page operations, map page and OOB buffers for DMA, optionally switch ECC for boot-ROM blocks, start the NFC transfer, wait for IRQ and transfer-ready status, unmap DMA, copy sys-data/OOB bytes, parse BCH status, restore normal ECC, and return max bitflips.

## Dependencies

The driver depends on OF, platform devices, clocks, interrupts, completions, DMA mapping, raw NAND `exec_op`, MTD OOB layouts, and MMIO polling. It uses per-variant OF match data for PX30, RK2928, and RV1108-compatible controllers.

## Integration Points

- Device-tree compatibles: `rockchip,px30-nfc`, `rockchip,rk2928-nfc`, and `rockchip,rv1108-nfc`.
- Child NAND nodes provide `reg` chip-selects and required MTD labels; boot media can provide `rockchip,boot-blks` and `rockchip,boot-ecc-strength`.
- NAND core integration uses `nand_controller_ops` attach/exec/setup hooks and custom ECC page/OOB callbacks.
- PM integration disables clocks on suspend and reenables clocks plus resets each target on resume.

## Risks

- 16-bit bus width is unsupported.
- Hardware ECC assumes 1024-byte ECC steps when it auto-selects geometry.
- Boot-ROM blocks can require a different ECC strength; raw operations return `-EIO` when the framework cannot represent that alternate strength.
- OOB layout is nontrivial: four sys-data bytes per step are shifted so boot-ROM page-address words and bad-block markers do not collide.
- ECC failure increments failure stats but `rk_nfc_read_page_hwecc()` returns 0 after logging an ECC error, which callers must interpret through MTD stats.
- DMA completion waits only 100 ms before warning and then separately polls transfer-ready status.
- Shared page/OOB buffers are reallocated as larger chips attach and must remain consistent for all registered chips.

## Test/Build Signals

- Build requires raw NAND, OF, Rockchip platform support, clocks, IRQs, DMA mapping, and PM sleep support.
- Probe should validate variant match data, clock enable, IRQ request, child chip-select uniqueness, MTD label presence, NAND scan, and MTD registration.
- Functional tests should cover each NFC generation, hardware ECC strength selection, raw/ECC page reads and writes, OOB-only writes, boot block ECC switching, BCH status parsing, command parser wait timeouts, suspend/resume reset behavior, and multi-chip cleanup.
