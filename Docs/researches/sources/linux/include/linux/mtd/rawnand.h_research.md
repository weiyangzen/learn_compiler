# Research: sources/linux/include/linux/mtd/rawnand.h

## Purpose
Defines the raw parallel NAND command set, option flags, timing models, controller/chip abstractions, ECC control, operation parser structures, chip identification tables, and raw NAND helper APIs.

## Important APIs/data structures
Important structures include `nand_chip`, `nand_controller`, `nand_controller_ops`, `nand_legacy`, `nand_chip_ops`, `nand_ecc_ctrl`, `nand_sdr_timings`, `nand_nvddr_timings`, `nand_interface_config`, operation instruction/pattern/parser types, `nand_parameters`, `nand_id`, `nand_ecc_caps`, `nand_flash_dev`, and manufacturer/secure-region descriptors. Macros define NAND commands/status bits, chip options, bad-block marker positions, ECC modes, timing helpers, and ID-table builders. APIs cover scanning, cleanup, reset/readid/status/erase/page program/read operations, OOB/raw page helpers, ECC configuration, software ECC wrappers, wait-ready helpers, chip select, data bit extraction, and DT GPIO chip-select parsing.

Local declaration scan: 96 macros, 59 struct declarations, 8 enum declarations. Notable declarations include structs `nand_chip`, `gpio_desc`, `nand_parameters`, `onfi_params`, `nand_id`, `nand_ecc_step_info`; enums `nand_ecc_engine_type`, `nand_ecc_placement`, `nand_ecc_algo`, `nand_interface_type`, `nand_interface_type`, `nand_op_instr_type`.

## Control flow
Controller drivers initialize a `nand_chip`, attach a `nand_controller`, optionally provide exec-op/setup-interface hooks, scan IDs/ONFI/JEDEC parameters, configure timings and ECC, then MTD operations are translated into standardized NAND operations or legacy callbacks. Page I/O flows through ECC read/write hooks and bad-block handling.

## Dependencies
Includes MTD core, generic NAND core, flashchip state, bad-block marker support, JEDEC and ONFI parameter definitions, mutex, OF, and kernel types. Direct include scan: `<linux/mtd/mtd.h>`, `<linux/mtd/nand.h>`, `<linux/mtd/flashchip.h>`, `<linux/mtd/bbm.h>`, `<linux/mtd/jedec.h>`, `<linux/mtd/onfi.h>`, `<linux/mutex.h>`, `<linux/of.h>`, plus 1 more.

## Integration points
This is the main contract for raw NAND controller drivers, NAND manufacturer tables, ECC engines, and the MTD core.

## Risks
The header mixes modern exec-op APIs with deprecated legacy callbacks; new code should avoid legacy paths. Timing negotiation, bus width, ECC placement, and bad-block marker rules must match both controller and chip. Incorrect option flags can disable subpage writes, BBT scans, or timing changes unexpectedly.

## Test/build signals
Build signals include raw NAND core, controller drivers, and ECC variants. Runtime signals include successful chip scan, ONFI/JEDEC decoding, timing setup, ECC-correct reads, OOB/raw page tests, bad-block table behavior, and suspend/resume.
