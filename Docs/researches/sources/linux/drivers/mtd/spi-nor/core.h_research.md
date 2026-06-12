# Research: sources/linux/drivers/mtd/spi-nor/core.h

## Purpose

`core.h` is the private SPI NOR framework header shared by the core, SFDP parser, OTP support, debugfs, locking, sysfs, and manufacturer-specific tables. It defines operation templates, internal flags, flash parameter structures, fixup hook contracts, manufacturer/part descriptors, and internal helper prototypes used to assemble a detected flash into an MTD device.

## Important APIs/Data Structures

- SPI memory operation macros describe standard commands: read ID, write enable/disable, read/write status/configuration registers, enter/exit 4-byte mode, bank-register write, global unlock, die erase, sector erase, read, page program, and soft reset.
- `enum spi_nor_option_flags` defines runtime `nor->flags` bits such as 4-byte opcode support, 4BAIT, lock support, 16-bit status register behavior, soft reset, volatile software protection, RWW, ECC, no-WP, and swap16.
- `struct spi_nor_read_command` and `struct spi_nor_pp_command` store opcode/protocol and read timing settings for each hardware capability.
- `enum spi_nor_read_command_index` and `enum spi_nor_pp_command_index` define capability priority slots for single, dual, quad, octal, and DTR modes.
- Erase structures: `struct spi_nor_erase_type`, `struct spi_nor_erase_command`, `struct spi_nor_erase_region`, and `struct spi_nor_erase_map`.
- OTP structures: `struct spi_nor_otp_organization`, `struct spi_nor_otp_ops`, and `struct spi_nor_otp`.
- `struct spi_nor_flash_parameter` is the mutable probe-time parameter block for flash size, page size, address width, bank/die layout, hardware capabilities, erase map, OTP, mode-switch hooks, ready hook, locking ops, and private data.
- `struct spi_nor_fixups` defines manufacturer/part hook points: `default_init`, `post_bfpt`, `smpt_read_dummy`, `smpt_map_id`, `post_sfdp`, and `late_init`.
- `struct flash_info`, `SNOR_ID()`, and `SNOR_OTP()` describe static part-table metadata.
- `struct spi_nor_manufacturer` exports manufacturer part arrays and optional manufacturer-wide fixups.

## Control Flow

The header itself has no runtime control flow, but it defines the initialization contract used by `core.c`: static `flash_info` data seeds `spi_nor_flash_parameter`, fixup hooks modify it at specific points, SFDP parsing fills or corrects capabilities and erase maps, and the core selects final MTD-visible operations. The inline `mtd_to_spi_nor()` converts MTD callbacks back to the containing SPI NOR object. The inline `spi_nor_needs_sfdp()` uses `flash_info.size == 0` as the signal that SFDP must provide size and capabilities.

## Dependencies

`core.h` includes `sfdp.h` for BFPT and parameter-header definitions used in fixup signatures. It assumes public SPI NOR types, SPI memory operation macros, MTD types, Linux bit helpers, and size constants are available through including translation units. The manufacturer extern declarations link this header to many table files beyond this subset, while debugfs declarations are conditional on `CONFIG_DEBUG_FS`.

## Integration Points

- Manufacturer files construct `flash_info` arrays with `SNOR_ID()`, flags, no-SFDP flags, fixup flags, OTP layouts, and fixup pointers.
- SFDP parsing fills `struct spi_nor_flash_parameter`, calls fixup signatures declared here, and uses erase map helpers implemented in `core.c`.
- OTP and locking modules install MTD callbacks based on `params->otp.ops` and `params->locking_ops`.
- Debugfs uses flag definitions, command arrays, erase maps, and cached parameters for human-readable reporting.
- Controller/core code shares the prototypes for register access, data access, address-mode changes, quad enable routines, and hardware-capability mapping.

## Risks

- Runtime flag bits must remain synchronized with debugfs flag-name arrays; the header comments explicitly call this out.
- `flash_info.size == 0` is overloaded as the SFDP-required marker; accidental zero/nonzero values can force the wrong initialization path.
- `SPI_NOR_RDSR2_OP` is declared with `DATA_OUT` even though it represents a read status-register-2 operation; users must rely on existing behavior and tests to catch transport issues.
- `SNOR_ID()` and `SNOR_OTP()` create compound literals; misuse outside static initializers or with unexpected lifetime assumptions would be unsafe.
- Fixup hooks can mutate central parameters; poorly ordered or overly broad hooks can conflict with SFDP-derived capabilities.

## Test/Build Signals

- Compile all SPI NOR translation units to validate structure fields, extern manufacturer symbols, and conditional debugfs stubs.
- Debugfs flag output is a practical runtime check that `enum spi_nor_option_flags` still matches `debugfs.c`.
- Adding a new part should build with `SNOR_ID()` metadata and probe through either the SFDP or no-SFDP path without missing mandatory fields.
