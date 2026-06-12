# Research: sources/linux/drivers/mtd/nand/raw/marvell_nand.c

## Purpose

`marvell_nand.c` is the raw NAND controller driver for Marvell PXA3xx, Armada 370, Armada 8K, and AC5 style NAND Flash Controllers. It supports two hardware generations: NFCv1, used by PXA-style platforms with Hamming-only ECC and optional DMA, and NFCv2, used by Armada-style platforms with BCH-capable hardware ECC and no DMA path in this driver. The file bridges the generic raw NAND `exec_op` interface and MTD page/OOB operations to Marvell NDCB command registers, data FIFO transfers, ready/busy handling, timing programming, ECC layout translation, chip discovery, and platform/OF registration.

## Important APIs and Data Structures

- `struct marvell_nfc` is the controller state. It owns `struct nand_controller`, MMIO base, clocks, interrupt completion, chip list, selected chip tracking, capability flags, and optional PXA DMA resources.
- `struct marvell_nand_chip` embeds `struct nand_chip` and stores per-chip state: ECC layout, cached `NDCR`/`NDTR0`/`NDTR1` register values, address-cycle count, selected die, and one or more `struct marvell_nand_chip_sel` entries.
- `struct marvell_nfc_caps` describes SoC differences: maximum CS/RB pins, need for a system-controller regmap, legacy binding mode, NFCv2 support, DMA support, and maximum timing mode.
- `struct marvell_hw_ecc_layout` and `marvell_nfc_layouts[]` encode the controller-specific data/spare/ECC interleavings needed for Hamming and BCH modes.
- `struct marvell_nfc_op` is the internal parsed representation of a NAND suboperation, mainly the `NDCB[0..3]` command words plus delay and data-instruction metadata.
- The key controller callbacks are `marvell_nand_attach_chip()`, `marvell_nfc_exec_op()`, and `marvell_nfc_setup_interface()` through `marvell_nand_controller_ops`.
- The hardware ECC callbacks installed on `chip->ecc` include Hamming and BCH variants of `read_page`, `read_page_raw`, `read_oob`, `write_page`, `write_page_raw`, and `write_oob`.

## Control Flow

Probe starts in `marvell_nfc_probe()`: allocate controller state, initialize `nand_controller`, map registers, fetch and enable clocks, request the IRQ, load SoC capabilities from platform ID or OF match data, initialize/reset hardware, optionally configure NFCv1 DMA, and then scan NAND children with `marvell_nand_chips_init()`.

Chip initialization is handled by `marvell_nand_chip_init()`. It parses legacy platform data or child-node `reg` and `nand-rb` properties, validates CS/RB allocation against `marvell_nfc_caps`, allocates a variable-sized `marvell_nand_chip`, sets the flash node, records initial timing registers, enables bus-width autodetection, calls `nand_scan()`, and registers the resulting MTD device.

Generic NAND operations enter `marvell_nfc_exec_op()`. It selects the requested target, then dispatches to either `marvell_nfcv1_op_parser` or `marvell_nfcv2_op_parser`. NFCv2 accepts monolithic transfers and "naked" command/address/data suboperations, while NFCv1 has specialized patterns for read ID, erase, status, reset, and ready waits. Parsed instructions become NDCB register writes through `marvell_nfc_parse_instructions()` and `marvell_nfc_send_cmd()`.

Data transfer is either PIO through the NDDB FIFO (`marvell_nfc_xfer_data_in_pio()` and `marvell_nfc_xfer_data_out_pio()`) or NFCv1 DMA through `marvell_nfc_xfer_data_dma()`. Command sequencing consistently uses `marvell_nfc_prepare_cmd()`, data transfer, and `marvell_nfc_end_cmd()`/`marvell_nfc_wait_cmdd()`.

Hardware ECC paths are selected during `marvell_nand_ecc_init()`. Hamming paths operate mostly as a monolithic page plus spare transfer. BCH paths split a page into layout chunks, issue monolithic/naked reads or writes, and use `marvell_nfc_hw_ecc_check_bitflips()` plus erased-page fallback checks to update MTD ECC statistics.

Remove and power-management paths unregister all chips, clean up NAND state, terminate/release DMA if used, disable clocks, and on resume reset volatile controller registers so the next target selection restores per-chip timings.

## Dependencies

This driver depends on the raw NAND/MTD core (`linux/mtd/rawnand.h`), platform device infrastructure, OF matching, clocks, interrupts/completions, MMIO helpers, and polling helpers. Some Armada platforms also require a syscon regmap referenced by `marvell,system-controller`. NFCv1 DMA support depends on DMAengine, PXA DMA support, DMA mapping, and a `"data"` DMA channel. Legacy PXA-style users can supply `struct pxa3xx_nand_platform_data`.

## Integration Points

- OF compatibles map to capability records: `marvell,armada-8k-nand-controller`, `marvell,ac5-nand-controller`, `marvell,armada370-nand-controller`, `marvell,pxa3xx-nand-controller`, and older legacy names.
- Legacy platform ID `"pxa3xx-nand"` maps to legacy PXA capabilities.
- Child NAND nodes provide `reg` for chip selects and `nand-rb` for ready/busy lines unless legacy bindings are active.
- NAND core integration happens through `nand_scan()`, `mtd_device_register()`, `nand_controller_ops`, `nand_op_parser`, ECC callbacks, BBT descriptors, and OOB layout callbacks.
- System-controller integration writes SoC mux, clock-gating, reset, and interrupt-enable bits for controllers that are not fully enabled by firmware.

## Risks

- ECC layout correctness is fragile. The hardware exposes nonstandard data/spare/ECC ordering, and several layouts place bad-block markers outside the usual OOB expectations.
- Some chip-select values are documented inconsistently; the driver supports CS1/CS3 selection with caveats and explicitly notes unreliable addressing documentation.
- NFCv1 has a hard maximum transfer chunk size and only Hamming ECC, so page size and ECC-strength combinations must be rejected correctly.
- BCH failure handling relies on re-reading ECC bytes or whole chunks to distinguish erased pages from real uncorrectable errors.
- DMA transfer length is rounded and uses a staging buffer; mismatched length assumptions can corrupt data if transfer sizing changes.
- Timing calculations depend on clock-rate interpretation observed from hardware, not fully documented in datasheets.

## Test and Build Signals

- Build coverage should include `CONFIG_MTD_RAW_NAND`, this platform driver, OF matching, clocks, IRQ support, and optionally `CONFIG_PXA_DMA` for NFCv1 DMA.
- Probe-time signals include successful MMIO mapping, clock enable, IRQ request, capability lookup, optional syscon lookup, DMA channel setup, `nand_scan()`, and `mtd_device_register()`.
- Runtime signals include no timeouts from `marvell_nfc_wait_ndrun()`, `marvell_nfc_end_cmd()`, or ready/busy waits; stable ECC corrected/failed counters; successful raw and ECC page/OOB reads and writes; and correct MTD partition visibility.
- Suspend/resume validation should confirm clocks are restored, controller reset occurs, and subsequent operations reprogram per-chip timing registers.
