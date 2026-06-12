# Research: sources/linux/drivers/mtd/spi-nor/macronix.c

## Purpose

`macronix.c` registers Macronix SPI NOR parts and implements Macronix-specific fixups, including quad-enable defaults, 4-byte opcode quirks, missing quad page-program capabilities, MX25L3255E late corrections, and Octal DTR mode switching through configuration register 2.

## Important APIs/Data Structures

- Local CR2 opcodes and addresses define read/write access to Macronix configuration register 2 mode and dummy-cycle fields.
- `mx25l25635_post_bfpt_fixups()` distinguishes MX25L25635F-like variants from reused-ID variants by BFPT 4-4-4 read support and sets `SNOR_F_4B_OPCODES`.
- `macronix_qpp4b_post_sfdp_fixups()` adds missing `SNOR_HWCAPS_PP_1_1_4` with `SPINOR_OP_PP_1_1_4_4B`.
- `mx25l3255e_late_init_fixups()` sets SR1 bit 6 quad enable and adds 1-4-4 page program in 3-byte mode.
- `macronix_nor_octal_dtr_en()` and `_dis()` write CR2 mode/dummy-cycle registers and verify the transition with JEDEC ID reads.
- `macronix_nor_default_init()` sets manufacturer-wide quad enable to SR1 bit 6.
- `macronix_nor_late_init()` supplies an EN4B/EX4B 4-byte address-mode method when absent and installs the Octal DTR mode switch.
- `macronix_nor_parts[]` contains many MX25/MX66/MX25U/MX25R/MX25UW entries plus an ID-only `0xc2` fallback for SFDP-capable Macronix parts needing hooks.

## Control Flow

Core matching selects a table entry or the broad Macronix manufacturer entry. Default init sets the QE method. SFDP parsing may invoke post-BFPT and post-SFDP fixups to correct 4-byte opcode and quad page-program data. Late init fills missing 4-byte mode and Octal DTR callbacks. When the final selected read/write protocols are 8D-8D-8D and volatile I/O mode switching is enabled, `core.c` calls `params->set_octal_dtr`, which writes CR2 fields and validates by reading ID in the new protocol.

## Dependencies

The file depends on `linux/mtd/spi-nor.h`, `core.h`, SFDP BFPT macros, SPI memory operation construction, and helpers from `core.c` such as `spi_nor_write_any_volatile_reg()`, `spi_nor_read_id()`, `spi_nor_set_pp_settings()`, and `spi_nor_sr1_bit6_quad_enable()`.

## Integration Points

- `spi_nor_macronix` is part of the core manufacturer list.
- Fixups integrate with default, post-BFPT, post-SFDP, and late initialization phases.
- Octal DTR mode switching integrates with `spi_nor_set_octal_dtr()` in `core.c`.
- The ID-only manufacturer entry allows generic SFDP initialization while preserving Macronix-wide fixups.
- RWW flag on `MX25UW51245G` feeds the core’s parallel locking path when banks and transport support it.

## Risks

- Reused JEDEC IDs require inference from BFPT capabilities; if variants advertise differently, 4-byte opcode selection can be wrong.
- Octal DTR transitions are stateful and depend on dummy cycles, command extension, ID read format, and volatile register writes; failures can strand the flash in an unexpected protocol until reset.
- The broad ID-only fallback applies manufacturer hooks to future Macronix parts, which is useful but can over-apply assumptions such as SR1 bit 6 QE.
- Missing or incorrect 4BAIT data is patched for known parts; similar omissions on new parts need explicit fixups.

## Test/Build Signals

- Build validates CR2 operation macros, fixup hooks, and the exported manufacturer.
- Debugfs should show corrected quad page-program capabilities for QPP4B parts and correct 4-byte opcode flags where applicable.
- Hardware tests should cover JEDEC ID verification after entering/exiting Octal DTR and read/write operations in 8D-8D-8D mode.
- RWW-capable MX25UW entries need concurrent read/program/erase stress to validate the core parallel-locking path.
