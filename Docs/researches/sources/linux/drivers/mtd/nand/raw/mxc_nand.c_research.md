# Research: sources/linux/drivers/mtd/nand/raw/mxc_nand.c

## Purpose

`mxc_nand.c` is the raw NAND controller driver for several Freescale/NXP i.MX NAND Flash Controller generations: i.MX21, i.MX27/i.MX31, i.MX25/i.MX35, i.MX51, and i.MX53. It abstracts generation-specific register layouts and quirks behind a devtype table, implements a NAND `exec_op` parser over the controller's command/address/page SRAM operations, supports hardware or software ECC, maps controller-specific OOB layouts, and registers MTD NAND devices with legacy partition parsers.

## Important APIs and Data Structures

- `struct mxc_nand_host` stores the embedded `nand_chip`, device, mapped main/spare/register windows, active CS, clock and IRQ state, completion, scratch buffer, ECC bookkeeping, and selected `mxc_nand_devtype_data`.
- `struct mxc_nand_devtype_data` is the main hardware abstraction. It provides function pointers for preset, page read, command/address send, page transfer, ID/status read, interrupt handling, ECC status extraction, OOB layout, chip selection, timing setup, and hardware-ECC toggling. It also stores register offsets, spare size, ECC byte defaults, and quirks.
- Generation records include `imx21_nand_devtype_data`, `imx27_nand_devtype_data`, `imx25_nand_devtype_data`, `imx51_nand_devtype_data`, and `imx53_nand_devtype_data`.
- OOB layout callbacks are split between v1 and v2/v3 layouts.
- `mxcnd_op_parser` translates generic NAND operation patterns into `mxcnd_do_exec_op()`.
- ECC callbacks include `mxc_nand_read_page()`, `mxc_nand_read_page_raw()`, `mxc_nand_read_oob()`, `mxc_nand_write_page_ecc()`, `mxc_nand_write_page_raw()`, and `mxc_nand_write_oob()`.

## Control Flow

Probe in `mxcnd_probe()` allocates host state and an initial scan buffer, sets up `nand_chip` and MTD parent/name, stores controller data, selects a flash node from a child named with prefix `nand` or the controller node, obtains the controller clock, loads match-data devtype, maps either one combined resource or separate IP/base resources for v3 controllers, derives main/spare/register windows from devtype offsets, installs the legacy `select_chip`, initializes completion, requests the IRQ, enables the clock, handles the i.MX21 IRQ-pending quirk, and scans/registers NAND through `nand_scan()` and `mtd_device_parse_register()`.

Attach flow in `mxcnd_attach_chip()` configures ECC defaults, installs OOB layout and page/OOB callbacks for on-host ECC, installs monolithic raw callbacks for software ECC, assigns i.MX-specific flash BBT descriptors when flash BBT is requested, resizes the scratch buffer to full page plus OOB, reruns the devtype `preset()` now that geometry is known, computes ECC bytes and strength, and limits usable OOB size to the controller's observed maximum of 218 bytes.

Generic NAND operations enter `mxcnd_exec_op()`, which uses `mxcnd_op_parser` and `mxcnd_do_exec_op()`. The operation executor sends command and address instructions through generation-specific helpers, detects READID and STATUS special cases, handles data-out by copying into main SRAM or full raw interleaved SRAM depending on ECC engine, triggers NFC input, handles data-in by invoking generation-specific page reads or ID/status helpers, then copies data back from controller SRAM.

Page ECC flows toggle hardware ECC around `nand_read_page_op()` or `nand_prog_page_op()`, use `copy_spare()` to shuffle natural OOB order to or from the controller's per-512-byte spare buffers, and update ECC status through generation-specific status registers. Software ECC raw access uses `copy_page_to_sram()` and `copy_page_from_sram()` to preserve a one-to-one raw page view despite the controller interleaving main and spare SRAM windows.

Timing setup is only implemented for the v2/i.MX25-style controller through `mxc_nand_v2_setup_interface()`, which computes clock rate and EDO/normal mode from SDR timings. Other devtypes set `NAND_KEEP_TIMINGS`.

## Dependencies

The driver depends on raw NAND/MTD core APIs, legacy MTD partition parsers (`cmdlinepart`, `RedBoot`, `ofpart`), platform devices, OF matching, clocks, IRQ/completion support, MMIO helpers, bitfield helpers, and the Linux cleanup attribute for scoped device-node handling.

## Integration Points

- OF compatibles are `fsl,imx21-nand`, `fsl,imx27-nand`, `fsl,imx25-nand`, `fsl,imx51-nand`, and `fsl,imx53-nand`.
- i.MX51/i.MX53 devtypes require separate IP and base resources; earlier devtypes use a combined resource with offsets.
- `nand_scan()` scans one chip for most controllers and four chips for the i.MX25-style controller.
- MTD registration uses `mtd_device_parse_register()` with command-line, RedBoot, and OF partition parsers.
- NAND core integration is through `nand_controller_ops`, `nand_op_parser`, ECC callbacks, OOB layout callbacks, BBT descriptors, and legacy `select_chip` clock gating.

## Risks

- Many code paths depend on devtype function pointers and offsets; a wrong OF compatible causes register accesses to the wrong windows.
- i.MX21 has a special interrupt-pending quirk where masking affects status visibility, so IRQ control differs from other variants.
- OOB and SRAM shuffling is subtle. The controller interleaves 512-byte data chunks and spare chunks, while the NAND core expects natural data plus OOB ordering.
- Hardware ECC strength and byte counts vary by generation and OOB size. The driver chooses 4-bit or 8-bit ECC on v2/v3 based on OOB bytes per 512-byte chunk.
- The driver limits used OOB size to 218 bytes to avoid corrupting ECC data on large-OOB devices.
- Only the v2 setup-interface path validates and programs timings; other generations preserve existing timings.

## Test and Build Signals

- Build coverage should include raw NAND/MTD, platform devices, OF, IRQs, clocks, and MTD partition parsing.
- Probe validation should show correct compatible match, resource mapping, IRQ request, clock enable, `nand_scan()`, devtype preset after attach, and MTD partition registration.
- Runtime tests should cover READID/STATUS, page read/write with hardware ECC, raw read/write under software ECC, OOB-only operations, BBT storage, multi-CS behavior on i.MX25, and clock gating through select/deselect.
- Error signals include operation timeout warnings from `wait_op_done()`, incorrect ECC stats, OOB corruption near the 218-byte cap, and timing setup rejection on v2 hardware.
