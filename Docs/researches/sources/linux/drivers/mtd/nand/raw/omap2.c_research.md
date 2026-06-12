# Research: sources/linux/drivers/mtd/nand/raw/omap2.c

## Purpose

`omap2.c` is the TI OMAP GPMC raw NAND glue driver. It connects NAND chips behind the GPMC controller to the raw NAND core, supports multiple data transfer modes using direct I/O, prefetch/posting, DMA, or IRQ-driven prefetch, configures Hamming and BCH ECC schemes, integrates with the ELM error-location module, parses platform/device-tree settings, and registers the MTD device.

## Important APIs/Data Structures

- `struct omap_nand_info` stores the embedded `nand_chip`, GPMC chip select, transfer type, ECC option, GPMC register block, DMA/IRQ state, ELM device, ready GPIO, and data transfer callbacks.
- Transfer helpers include `omap_nand_data_in()`, `omap_nand_data_out()`, prefetch variants, DMA-prefetch variants, and IRQ-prefetch variants.
- ECC helpers include `omap_enable_hwecc()`, `omap_calculate_ecc()`, `omap_correct_data()`, `omap_enable_hwecc_bch()`, BCH calculation helpers, `omap_elm_correct_data()`, `omap_read_page_bch()`, and `omap_write_page_bch()`.
- `omap_nand_attach_chip()` configures transfer and ECC behavior during raw NAND attach.
- `omap_nand_controller_ops` provides attach, detach, and `exec_op`.

## Control Flow

Probe allocates `omap_nand_info`, parses configuration, obtains GPMC NAND operations and MMIO FIFO resource, initializes a shared `nand_controller`, gets an optional ready/busy GPIO, sets flash-BBT options, assigns default direct I/O callbacks, scans one chip, registers the MTD device, and records driver data. Removal unregisters MTD, cleans software BCH state, releases DMA if allocated, and calls `nand_cleanup()`.

Attach first configures bad-block-table placement, then chooses data-transfer callbacks based on `xfer_type`: plain polled I/O, prefetch-polled, prefetch-DMA, or prefetch-IRQ. It validates ECC settings, then configures the requested ECC scheme. Software Hamming delegates to generic soft ECC; hardware Hamming installs OMAP Hamming callbacks; BCH modes install either software correction using the BCH library or hardware/ELM correction callbacks. For ELM modes it computes ECC pages and configures ELM before checking that available OOB bytes can hold ECC and markers.

The `exec_op` path writes commands and addresses to GPMC NAND command/address registers, transfers data through the selected callbacks, waits through GPIO or soft ready polling, and applies per-instruction delays.

## Dependencies

The driver depends on platform-device, OF/platform-data parsing, GPMC NAND register/operation APIs, GPIO descriptors, DMA engine, interrupts, completions, IO poll/delay helpers, raw NAND and MTD APIs, software BCH support, and ELM platform data. It consumes constants and enums from OMAP NAND platform headers.

## Integration Points

Board or device-tree data selects GPMC chip select, transfer mode, ECC scheme, ELM node, ready GPIO, and flash BBT behavior. The shared OMAP GPMC `nand_controller` serializes access to common ECC hardware across instances. The raw NAND core uses the driver's attach and `exec_op` hooks, while the ELM driver supplies BCH error locations for hardware BCH correction.

## Risks

The driver has many mode combinations, and each has different resource requirements: DMA channel, IRQs, ELM device, OOB capacity, or software BCH support. Prefetch engines can be busy and fall back to CPU copy, so performance and timing differ by runtime state. BCH layout reserves compatibility bytes and may mark BBT outside OOB when flash BBT is enabled. ELM device references are released in detach/error paths, so attach failure ordering matters. The checkout contains duplicated-looking function header lines in places such as `omap_nand_probe()` and `gen_true_ecc()`, so compilation should be verified before relying on the tree.

## Test/Build Signals

Build signals include successful compilation with the selected OMAP, GPMC, ELM, DMA, and BCH configs. Runtime signals include probe success, expected `"nand: using ..."` ECC messages, successful DMA or IRQ acquisition for selected transfer modes, ELM configuration success for BCH hardware modes, correct OOB-capacity validation, clean fallback when prefetch is busy, corrected/failed ECC statistics during read tests, and clean removal with DMA and BCH resources released.
