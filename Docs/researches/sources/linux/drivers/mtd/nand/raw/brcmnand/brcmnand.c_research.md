# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/brcmnand.c

## Purpose
This file is the shared Broadcom raw NAND controller implementation. It supports multiple controller revisions, multiple chip-selects, hardware ECC, OOB layout selection, low-level NAND operation execution, PIO transfers, FLASH_DMA or EDU DMA engines, write-protect handling, device-tree/platform-data probing, and suspend/resume state restore.

## Important APIs and Data Structures
The exported integration API is `brcmnand_probe()`, `brcmnand_remove()`, and `brcmnand_pm_ops`. `struct brcmnand_controller` stores global controller state: register bases, revision data, SoC hooks, clocks, IRQ completions, DMA/EDU state, flash cache, register-offset tables, geometry limits, feature flags, and host list. `struct brcmnand_host` represents one NAND chip-select and owns the `nand_chip`, platform device, CS number, and `struct brcmnand_cfg`.

`struct brcmnand_cfg` mirrors per-chip geometry and hardware configuration: device size, block/page/OOB sizes, address byte counts, ECC level, 1KiB-sector mode, and saved low-power state. Revision tables map logical registers to offsets for v2.1 through v7.2, while flash-DMA tables map DMA register revisions.

## Control Flow
`brcmnand_probe()` validates OF compatible data, allocates the controller, enables custom SoC I/O static-key support if needed, initializes completions and the NAND controller, maps NAND registers, enables the optional clock, detects controller revision, selects modern low-level-op execution for v5.0+ or legacy native-command execution for older revisions, maps flash cache, configures FLASH_DMA or EDU if available, disables auto device-ID/XOR addressing, configures write protect, registers controller-ready IRQ handling, then initializes each `brcm,nandcs` child or platform-data chip-select.

`brcmnand_init_cs()` wires NAND callbacks, sets on-host ECC page/OOB functions, forces 8-bit mode for READID, runs `nand_scan()`, and registers MTD partitions. `brcmnand_attach_chip()` configures DMA bounce-buffer use, validates and programs hardware ECC/geometry through `brcmnand_setup_dev()`, sets bitflip threshold, and chooses OOB layout.

Read paths call `brcmnand_read()`, which prefers DMA/EDU when possible and otherwise loops over 512-byte flash-cache sectors with `brcmnand_read_by_pio()`. It updates ECC stats, retries certain v7.0/v7.1 DMA false errors, verifies erased pages in software for older revisions, and reports corrected/failed ECC conditions in NAND-core-compatible form. Write paths clear/write OOB registers, disable write protect around program operations, choose DMA/EDU when safe, or program each flash-cache sector by PIO.

Generic NAND operations are handled by `brcmnand_exec_op()`. STATUS and RESET are special-cased; other operations dispatch through revision-selected instruction executors. Modern controllers use `CMD_LOW_LEVEL_OP` for command/address/data primitives. Legacy controllers translate selected NAND opcodes to native commands with `native_cmd_conv`.

## Dependencies
The file depends on raw NAND/MTD APIs, platform data, OF, clocks, IRQs/completions, DMA mapping/coherent allocation, MMIO helpers, static keys, `string_choices.h`, and `brcmnand.h`. Platform glue supplies optional `struct brcmnand_soc` hooks for interrupts, bus preparation, read-data behavior, or non-MMIO register access.

## Integration Points
Glue drivers (`bcm6368_nand.c`, `bcmbca_nand.c`, `bcma_nand.c`, `brcmstb_nand.c`, `iproc_nand.c`) call `brcmnand_probe()` and share `brcmnand_remove()`/PM ops. The core registers MTD devices for each chip-select, parses partitions, consumes `brcm,nandcs` child nodes, and supports fallback platform data.

## Risks
Revision handling is broad and register offsets/feature flags are critical. ECC configuration rejects unsupported modes and can shrink visible OOB to controller-accessible spare size. FLASH_DMA/EDU require aligned, non-vmalloc buffers and have separate error semantics. Interrupt loss falls back to polling/PIO in panic or missing-IRQ cases. Write-protect policy is module-param and board-property sensitive. The BCMA custom I/O static key is global once enabled.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND`. Runtime signals include detected controller revision, optional FLASH_DMA/EDU enablement, NAND geometry/ECC log from `brcmnand_print_cfg()`, successful child CS scan and MTD registration, ECC corrected/failed stats, DMA/EDU timeout logs, controller status-poll timeouts, and successful suspend/resume restoration with NAND reset.
