# Research: sources/linux/drivers/mtd/nand/raw/mtk_nand.c

## Purpose

`mtk_nand.c` is the raw NAND controller driver for MediaTek NFI controllers on MT2701, MT2712, and MT7622-class SoCs. It manages NFI register programming, DMA page transfers, integration with the external MediaTek ECC engine, FDM/free-OOB layout, bad-block-marker swapping, timing setup, subpage support, and platform/OF registration.

## Important APIs and Data Structures

- `struct mtk_nfc` is the controller state. It owns `struct nand_controller`, ECC configuration, NFI/pad clocks, `struct mtk_ecc *`, mapped NFI registers, IRQ completion, chip list, a scratch page buffer, assigned-CS mask, and SoC capability data.
- `struct mtk_nfc_nand_chip` embeds `struct nand_chip` and stores per-chip bad-mark controls, FDM sizing, spare bytes per sector, and selected CS lines.
- `struct mtk_nfc_caps` describes supported spare-size tables, page-format spare-field shift, NFI clock divider, maximum sector count, and maximum sector size.
- `struct mtk_nfc_bad_mark_ctl` holds the bad-block-marker swap function and the sector/position where the marker lands after hardware formatting.
- `struct mtk_nfc_fdm` records free-OOB/FDM register size and the bytes reserved for bad-block marker storage.
- Controller callbacks are `mtk_nfc_attach_chip()`, `mtk_nfc_setup_interface()`, and `mtk_nfc_exec_op()`.
- ECC page callbacks include raw and hardware-ECC read/write page, read/write OOB, and subpage read/write handlers.

## Control Flow

Probe in `mtk_nfc_probe()` allocates controller state, initializes the NAND controller, obtains the external MediaTek ECC provider with `of_mtk_ecc_get()`, loads SoC capability data, maps NFI registers, enables `nfi_clk` and `pad_clk`, requests the IRQ, sets a 32-bit DMA mask, stores driver data, and initializes all child NAND chips.

`mtk_nfc_nand_chip_init()` parses each child `reg` property, validates CS count and assignment, sets controller data, marks the chip as DMA-capable with subpage reads, defaults ECC engine type to `NAND_ECC_ENGINE_TYPE_ON_HOST`, installs ECC callbacks, sets MTD name and OOB layout, initializes the hardware, calls `nand_scan()`, registers the MTD, and links the chip.

Generic NAND operations enter `mtk_nfc_exec_op()`. The driver resets NFI hardware, enters custom operation mode, selects the target with runtime page-format configuration, and executes command, address, byte data-in/out, and wait-ready instructions one by one through PIO-style helpers.

Hardware-ECC page writes use `mtk_nfc_write_page()`. For ECC mode, it enables auto-format and hardware ECC in NFI, configures the external ECC engine for encode, copies data into the controller scratch buffer, swaps the bad-block marker into the hardware-visible position, writes FDM registers, and performs a DMA burst with `mtk_nfc_do_write_page()`. Raw writes preformat the scratch buffer with interleaved data/OOB and per-sector ECC CRC for subpages as needed.

Reads use `mtk_nfc_read_subpage()`. It computes sector range and raw/ECC length, issues a page read at the formatted column, maps the destination buffer for DMA, enables NFI read/AHB/DMA and optionally ECC decode, starts a burst, waits for IRQ and byte counter completion, waits for ECC decode, reads FDM registers, updates ECC stats, unmaps DMA, and swaps the bad-block marker back into the normal OOB/data view.

Attach-time ECC setup in `mtk_nfc_ecc_init()` requires on-host ECC, derives ECC step size and strength from NAND requirements when not specified, adjusts for controller-supported 512/1024-byte sectors, selects spare bytes per sector, and asks the ECC engine to adjust strength. `mtk_nfc_set_fdm()` and `mtk_nfc_set_bad_mark_ctl()` then establish the OOB layout and marker mapping.

## Dependencies

The driver depends on raw NAND/MTD core APIs, DMA mapping, platform devices, interrupts/completions, clocks, OF matching, MMIO polling, and the MediaTek ECC provider API in `linux/mtd/nand-ecc-mtk.h`. It requires an ECC engine device available through `of_mtk_ecc_get()`.

## Integration Points

- OF compatibles `mediatek,mt2701-nfc`, `mediatek,mt2712-nfc`, and `mediatek,mt7622-nfc` select different spare-size tables and controller limits.
- Required clocks are `"nfi_clk"` and `"pad_clk"`.
- Child NAND nodes provide one or two `reg` chip-select entries.
- The MTD OOB layout exposes FDM free bytes per sector and places hardware ECC bytes after all FDM regions.
- NAND core integration uses `nand_scan()`, `mtd_device_register()`, `nand_controller_ops`, custom ECC callbacks, subpage callbacks, and `mtd_set_ooblayout()`.
- Power management disables/enables clocks and resets NAND chips on resume.

## Risks

- The driver is tightly coupled to the external MediaTek ECC engine. Probe defers or fails if the ECC provider is unavailable, and runtime page paths depend on ECC encode/decode completion.
- Bad-block-marker swapping is easy to break because the marker can reside inside formatted data rather than a normal OOB position for large pages.
- FDM/free-OOB sizing depends on selected ECC strength, parity bits, spare-size tables, and sector size; small OOB devices can force strength changes.
- Raw and ECC views use different buffer layouts. Subpage writes must precompute sector CRC/ECC data and preserve untouched sectors.
- DMA completion and NFI byte-counter completion are separate signals; both must be checked to avoid partially transferred pages.
- 16-bit bus width is explicitly unsupported.

## Test and Build Signals

- Build coverage should include raw NAND/MTD, MediaTek ECC support, DMA mapping, clocks, OF, IRQs, and PM sleep if enabled.
- Probe should show successful ECC provider acquisition, clock enable, IRQ request, DMA mask setup, child `nand_scan()`, ECC size/strength logging, and MTD registration.
- Runtime validation should include hardware-ECC page read/write, raw page/OOB read/write, subpage read/write, erased-page handling, bad-block-marker placement, ECC corrected/failed counters, and suspend/resume reset behavior.
- Timeout signals to watch are NFI command/address mode entry, DMA AHB done, address/byte counter completion, ECC decode completion, and busy-wait polling.
