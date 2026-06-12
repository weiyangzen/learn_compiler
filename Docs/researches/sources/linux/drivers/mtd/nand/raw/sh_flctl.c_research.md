# Research: sources/linux/drivers/mtd/nand/raw/sh_flctl.c

## Purpose

`sh_flctl.c` implements the Renesas/SuperH FLCTL raw NAND controller driver. It exposes one NAND chip through the raw NAND core using legacy callbacks, supports platform-data and one OF match path, and optionally uses the controller's 4-symbol hardware ECC mode plus SuperH DMA channels for FIFO transfers.

## Important APIs/Data Structures

- `struct sh_flctl` is the controller-private object, defined by the included platform header and populated with register base, NAND chip, DMA channels, runtime PM state, command state, address-cycle counts, and a staging buffer.
- `flctl_4secc_oob_smallpage_ops` and `flctl_4secc_oob_largepage_ops` define OOB placement for 4-symbol ECC. Small pages put ECC at offset 0 and free bytes at 12..15; large pages use 16-byte per-sector OOB slices with ECC at offset `section * 16 + 6`.
- `flctl_4secc_smallpage` and `flctl_4secc_largepage` customize bad-block marker scanning when hardware ECC is active.
- Legacy NAND callbacks are installed in probe: `read_byte`, `read_buf`, `write_buf`, `select_chip`, and a custom `cmdfunc`.
- `flctl_nand_controller_ops.attach_chip` finalizes page-size, address-cycle, bus-width, and ECC configuration after identification.

## Control Flow

Probe maps registers, requests the FLSTE IRQ, loads platform data or parses OF configuration, initializes runtime PM, tries to set up paired FIFO0 DMA channels, installs legacy NAND callbacks, and calls `nand_scan()` followed by `mtd_device_register()`.

Command execution is centralized in `flctl_cmdfunc()`. It records sequential-program state on `NAND_CMD_SEQIN`, emits erase/status/reset/read-id sequences directly, and either performs normal FIFO reads/writes or dispatches to the hardware-ECC page/OOB helpers. The normal path programs command/address registers with `set_cmd_regs()` and `set_addr()`, starts translation with `start_translation()`, transfers through `FLDTFIFO`, and waits for `TREND`.

Hardware ECC page reads use `execmd_read_page_sector()`: one 512-byte sector at a time is read from the data FIFO, the ECC FIFO is checked by `wait_recfifo_ready()`, and repairable errors are patched directly in `done_buff`. Hardware ECC writes split data and 16-byte OOB/ECC sectors across `FLDTFIFO` and `FLECFIFO`.

## Dependencies

- Linux raw NAND core, MTD registration, partition handling, and legacy NAND operation callbacks.
- `linux/mtd/sh_flctl.h` for register offsets, bit definitions, `struct sh_flctl`, and platform data.
- Runtime PM and device PM QoS for chip selection latency handling.
- DMAEngine plus SuperH DMA channel filtering from `linux/sh_dma.h`; DMA is optional and falls back to PIO.
- OF match data for `renesas,shmobile-flctl-sh7372`.

## Integration Points

- Platform data supplies `flcmncr_val`, partitions, DMA slave IDs, and hardware-ECC/HOLDEN flags. OF supplies equivalent SoC config for SH7372.
- NAND core calls `attach_chip` after detection, so page size and device capacity drive FLCTL address-cycle selection.
- MTD clients see either platform-provided partitions or a registered whole MTD device.
- The DMA path is transparent to higher layers because all NAND data still passes through the same `done_buff` staging buffer.

## Risks

- This driver relies on legacy `cmdfunc` behavior and a staging buffer rather than the newer `exec_op` parser, making command sequencing more fragile.
- Hardware ECC has custom OOB and bad-block marker layouts; changing OOB assumptions can break bad-block handling or existing flash images.
- DMA is requested through legacy SuperH slave IDs and only enabled when both TX and RX are available. Mapping or submit failures release DMA permanently and use PIO.
- Several waits use fixed polling loops or 3 second DMA timeout values; hung hardware can degrade to timeout paths with partial controller state.
- Only chip number 0 is accepted by `flctl_select_chip()`, and unexpected chip numbers trigger `BUG()`.

## Test/Build Signals

- Build coverage requires the raw NAND, MTD, DMAEngine, runtime PM, and SuperH FLCTL platform header configuration.
- Useful runtime signals are timeout messages from `wait_completion()`, FIFO wait helpers, DMA completion timeouts, and FLSTE IRQ logs.
- Functional tests should cover read ID, erase, page read/write, OOB read/write, hardware ECC correction/failure accounting, and DMA fallback to PIO.
- Regression risk is highest around OOB layout, bad-block marker preservation, and 16-bit bus address shifting.
