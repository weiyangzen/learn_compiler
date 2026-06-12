# Research: sources/linux/drivers/mtd/nand/raw/meson_nand.c

## Purpose

`meson_nand.c` is the raw NAND controller driver for Amlogic Meson GXL and AXG NAND Flash Controllers. It provides DMA-based page and raw-buffer transfers, controller command FIFO sequencing, hardware BCH ECC setup, OOB layout mapping, ready/busy waiting with or without a wired RB pin, boot-page short-mode handling, clock-divider management, and platform/OF registration.

## Important APIs and Data Structures

- `struct meson_nfc` is the controller object. It embeds `struct nand_controller`, keeps core/device/NAND clocks, mapped NFC and eMMC clock registers, command FIFO staging, completion, chip list, SoC ECC capability data, DMA addresses, current timing, selected CE/RB parameters, assigned-CS mask, and a `no_rb_pin` mode flag.
- `struct meson_nfc_nand_chip` embeds `struct nand_chip` and stores per-chip clock/timing values, boot-page layout properties, selected CS lines, BCH mode, and data/info DMA buffers.
- `struct meson_nand_ecc`, `meson_ecc[]`, `meson_gxl_ecc_caps`, and `meson_axg_ecc_caps` define supported BCH strengths and step sizes.
- `struct nand_rw_cmd` models the fixed command/address sequence for page read/write operations.
- Controller callbacks are `meson_nand_attach_chip()`, `meson_nand_detach_chip()`, `meson_nfc_setup_interface()`, and `meson_nfc_exec_op()`.
- ECC callbacks include `meson_nfc_read_page_hwecc()`, `meson_nfc_read_page_raw()`, `meson_nfc_write_page_hwecc()`, `meson_nfc_write_page_raw()`, and OOB read variants.

## Control Flow

Probe starts in `meson_nfc_probe()`: allocate controller state, load SoC-specific `meson_nfc_data`, initialize the NAND controller and completion, map `"nfc"` and `"emmc"` resources, initialize the controller clock tree with `meson_nfc_clk_init()`, clear configuration, request the IRQ, set a 32-bit DMA mask, and scan child NAND nodes through `meson_nfc_nand_chips_init()`.

Each NAND child is initialized by `meson_nfc_nand_chip_init()`. It validates the `reg` property against the two supported CE lines, records selected CS lines, wires the NAND chip to the controller, sets `NAND_USES_DMA`, detects optional `nand-rb`, calls `nand_scan()`, reads boot-page properties for boot-medium devices, registers the MTD, and links the chip into the controller list.

Generic small operations use `meson_nfc_exec_op()`. It first checks raw data lengths against `NFC_CMD_RAW_LEN`, selects the chip, then emits command, address, data-in, data-out, and wait-ready instructions into the NFC command register. Data instructions use DMA through `meson_nfc_read_buf()` and `meson_nfc_write_buf()`, with bounce buffers when the NAND core gives an unaligned or stack buffer.

Page operations use a more specialized flow. `meson_nfc_rw_cmd_prepare_and_execute()` emits READ0/SEQIN, address cycles, optional READSTART, and waits for read readiness. `meson_nfc_dma_buffer_setup()` maps the per-chip data buffer and info buffer, `meson_nfc_cmd_access()` chooses raw/ECC/boot short-mode transfer command fields and optional scrambling seed, and `meson_nfc_wait_dma_finish()` drains the command pipeline. Reads additionally wait for the info buffer ECC-complete bit before unmapping.

ECC status is decoded from per-step info words by `meson_nfc_ecc_correct()`. Correctable counts update `mtd->ecc_stats.corrected`; uncorrectable steps may fall back to erased-page checks, and scrambling-specific all-FF handling can return an erased result. OOB free bytes are the two user bytes per ECC step, while ECC bytes follow those bytes within each step.

## Dependencies

The driver depends on raw NAND/MTD core APIs, DMA mapping, platform devices, interrupts/completions, clocks and clock-provider divider APIs, OF matching, MMIO polling, and task-stack checks for DMA-safe buffer decisions. Hardware behavior also depends on the eMMC clock register block because the NAND clock divider is implemented there.

## Integration Points

- OF compatibles `amlogic,meson-gxl-nfc` and `amlogic,meson-axg-nfc` select different ECC capability tables.
- Controller resources are named `"nfc"` and `"emmc"`, and clocks are named `"core"` and `"device"`; the driver registers its own NAND divider clock.
- NAND child nodes must provide `reg`; optional `nand-rb` selects the only supported RB pin or leaves the driver in no-RB-pin interrupt wait mode.
- Boot-medium NAND nodes require `amlogic,boot-pages` and `amlogic,boot-page-step`.
- NAND core integration uses `nand_scan()`, `nand_ecc_choose_conf()`, `mtd_device_register()`, controller callbacks, ECC callbacks, and `mtd_set_ooblayout()`.

## Risks

- Ready/busy handling has two modes. The no-RB-pin path depends on status-command interrupt behavior and must send READ0 as a terminator for some operations.
- The command FIFO is pipelined, so callers rely on extra idle commands from `meson_nfc_drain_cmd()` to guarantee completion.
- DMA safety checks are strict about alignment, stack buffers, and virtual-address validity; missed bounce buffering would break `exec_op` data transfers.
- Boot short-mode forces BCH8/1K behavior and scrambling for selected pages, which can diverge from normal page ECC settings.
- ECC info completion is polled from DMA-updated memory with barriers and explicit DMA sync; ordering mistakes can misread ECC status.
- The driver rejects 16-bit bus width and raw writes larger than `NFC_CMD_RAW_LEN`; board descriptions must match those limitations.

## Test and Build Signals

- Build should cover `CONFIG_MTD_RAW_NAND`, DMA mapping, clock framework, platform IRQs, and OF support.
- Probe success is indicated by mapped `"nfc"`/`"emmc"` resources, clock enable and divider registration, IRQ request, DMA mask setup, child `nand_scan()`, and MTD registration.
- Runtime validation should exercise raw `exec_op` reads/writes with aligned and unaligned buffers, hardware-ECC page reads/writes, OOB reads, no-RB-pin and RB-pin waits where hardware allows, and boot-page access if `NAND_IS_BOOT_MEDIUM` is set.
- ECC test signals include sane corrected/failed counts, all-FF erased-page handling under scrambling, and no command FIFO or DMA wait timeouts.
