# Research: sources/linux/drivers/mtd/parsers/Kconfig

## Purpose

This Kconfig file defines MTD partition parser options. It controls availability of parser modules for platform/vendor layouts, command-line partitions, device-tree partitions, RedBoot tables, AFS, Qualcomm SMEM, Sercomm, and other formats.

## Important APIs/Data Structures

- Options include `MTD_BCM47XX_PARTS`, `MTD_BCM63XX_PARTS`, `MTD_BRCM_U_BOOT`, `MTD_CMDLINE_PARTS`, `MTD_OF_PARTS`, `MTD_AFS_PARTS`, `MTD_PARSER_TPLINK_SAFELOADER`, `MTD_PARSER_TRX`, `MTD_SHARPSL_PARTS`, `MTD_REDBOOT_PARTS`, `MTD_QCOMSMEM_PARTS`, and `MTD_SERCOMM_PARTS`.
- `MTD_OF_PARTS_BCM4908` and `MTD_OF_PARTS_LINKSYS_NS` are sub-options under OF partition parsing.
- RedBoot has sub-options for directory block, unallocated partition creation, and read-only flags.

## Control Flow

Kernel configuration selects one or more partition parser options. The sibling Makefile maps each option to the parser object included in the build. At runtime, parser registration in each implementation file determines which parser can be selected by MTD device registration and device-tree compatible strings.

## Dependencies

Options depend on relevant platform or parser infrastructure, including MTD partition support, OF support for device-tree parsers, and parser-specific prerequisites. The AFS option builds the ARM Firmware Suite parser implemented in `afs.c`.

## Integration Points

This file is the configuration front end for `drivers/mtd/parsers/Makefile`. It indirectly controls which `module_mtd_part_parser()` registrations exist and therefore which partition layouts can be discovered for MTD devices.

## Risks

Disabling the correct parser can make flash contents appear unpartitioned even when the MTD device probes successfully. Some parser options encode legacy platform assumptions; enabling too many parsers can increase auto-detection ambiguity. RedBoot tuning options can alter visible partition sets and write-protection behavior.

## Test/Build Signals

Build signals are expected parser objects appearing for enabled options and disappearing when disabled. Runtime signals are parser registration messages or successful partition creation for the selected layout, especially `MTD_AFS_PARTS` producing the `afs` parser.
