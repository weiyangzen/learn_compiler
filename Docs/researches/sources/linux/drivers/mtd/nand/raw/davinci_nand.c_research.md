# Research: sources/linux/drivers/mtd/nand/raw/davinci_nand.c

## Purpose

This file implements the raw NAND driver for TI DaVinci-family and Keystone NAND controllers attached through the asynchronous external memory interface. It supports platform data and firmware properties, multiple chip-select arrangements, 1-bit hardware Hamming ECC, 4-bit hardware BCH/syndrome ECC, software/on-die/no ECC modes, AEMIF timing programming, and MTD registration.

## Important APIs/Data Structures

- `struct davinci_nand_pdata` describes board configuration: ALE/CLE masks, core chip select, optional package chip-select mask, partition table, ECC engine/placement/bits, NAND options, BBT options, and optional BBT descriptors.
- `struct davinci_nand_info` is runtime state: `nand_controller`, `nand_chip`, platform device, read/write ECC mode flag, controller registers, NAND data window, current chip-select address, ALE/CLE/chip-select masks, core chip select, clock, and parent AEMIF device.
- ECC callback families are `nand_davinci_hwctl_1bit`, `nand_davinci_calculate_1bit`, `nand_davinci_correct_1bit`, and the corresponding 4-bit functions.
- OOB layout callbacks cover special 4-bit ECC layouts for small-page and large-page boot-medium cases.
- `davinci_nand_controller_ops` provides `attach_chip`, `exec_op`, and `setup_interface`.

## Control Flow

Probe obtains platform data directly or builds it from device properties such as `ti,davinci-chipselect`, ALE/CLE masks, ECC mode, ECC bits, bus width, and BBT use. It validates the core chip select, maps the NAND data resource and controller/AEMIF register resource, enables the AEMIF clock, initializes runtime state, copies options/BBT descriptors into the NAND chip, enables NAND mode for the selected CS in `NANDFCR`, initializes the NAND controller, and calls `nand_scan` for one or two chip-selects depending on `mask_chipsel`. It then registers MTD partitions from platform data or registers the whole device.

`davinci_nand_attach_chip` chooses ECC behavior. No/on-die/soft modes are passed through or normalized. On-host 4-bit mode validates geometry, reserves the singleton 4-bit ECC engine, installs BCH callbacks and erased-page checking, and selects OOB layout/read-page behavior based on chunk count and boot-medium status. Otherwise it configures 1-bit Hamming ECC. All on-host hardware ECC uses 512-byte steps.

NAND operations run through `davinci_nand_exec_op`, which computes `current_cs` from the operation CS and chip-select mask, then executes command, address, data-in, data-out, and wait-ready instructions. Data transfers choose 8/16/32-bit repeated I/O based on alignment and `force_8bit`. Wait-ready polls `NANDFSR`. Interface setup converts SDR timing constraints to AEMIF chip-select timing fields and commits them through the parent AEMIF device.

## Dependencies

The driver depends on platform devices, optional OF/device properties, the TI AEMIF memory timing API, raw NAND/MTD APIs, clocks, MMIO accessors, polling helpers, and kernel partition data. It assumes the parent device exposes an `aemif_device` through `dev_get_drvdata(pdev->dev.parent)`.

## Integration Points

- Registers as platform driver `davinci_nand`, matching `ti,davinci-nand` and `ti,keystone-nand`.
- Uses raw NAND `exec_op` and `setup_interface` paths rather than legacy command callbacks.
- Integrates timing setup with `aemif_check_cs_timings` and `aemif_set_cs_timings`.
- Registers MTD partitions from platform data when present, otherwise uses default MTD registration.
- Sets NAND flash node from the platform device firmware node and carries board-provided NAND/BBT options into the raw NAND core.

## Risks

- The global `ecc4_busy` permits only one 4-bit hardware ECC user, and removal clears it only when `chip->ecc.placement == NAND_ECC_PLACEMENT_INTERLEAVED`, while attach does not set that placement for the 4-bit path in this file; this can leave the singleton busy after remove.
- 4-bit ECC correction depends on hardware syndrome/address-calculation sequencing and polling states that are easy to regress.
- The driver supports several legacy platform-data combinations, so firmware defaults such as ALE/CLE masks and Keystone subpage behavior are compatibility-sensitive.
- AEMIF timing math has many derived constraints; invalid clock rates or timing values can fail setup or misprogram bus margins.
- 4-bit ECC layout choices affect bad-block markers, BBT markers, boot compatibility, and UBI/subpage behavior.

## Test/Build Signals

- Build coverage needs raw NAND/MTD, platform device support, `linux/memory/ti-aemif.h`, clocks, and optional OF matching.
- Probe success requires valid platform data/properties, two memory resources, AEMIF clock, parent AEMIF device, NAND mode programming, scan, and MTD registration.
- ECC tests should cover 1-bit correction, 4-bit corrected/uncorrectable cases, erased-page behavior, OOB layout region enumeration, and boot-medium large-page layout.
- Interface tests should exercise `NAND_DATA_IFACE_CHECK_ONLY` and actual AEMIF timing programming.
