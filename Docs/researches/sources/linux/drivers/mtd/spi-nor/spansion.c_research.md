# Research: sources/linux/drivers/mtd/spi-nor/spansion.c

## Purpose
This file registers the Spansion/Cypress SPI NOR manufacturer table and supplies the vendor-specific fixups needed for older Spansion parts and newer Cypress S25/S28 families. It corrects SFDP gaps, manages Cypress volatile registers, configures 4-byte addressing, quad enable, octal DTR, ECC write granularity, and status-register error clearing.

## Important APIs/data structures
The exported integration object is `spi_nor_spansion`, a `struct spi_nor_manufacturer` with `spansion_nor_parts` and global `spansion_nor_fixups`. The parts table uses `struct flash_info` entries with `SNOR_ID`, `no_sfdp_flags`, `fixup_flags`, `mfr_flags`, and per-part `struct spi_nor_fixups`. `struct spansion_nor_params` stores the status-clear opcode selected from `USE_CLSR` or `USE_CLPEF`. Cypress helpers build `spi_mem_op` transactions for RDAR/WRAR, EN4B/EX4B, CLSR/CLPEF, die erase, and octal-DTR mode switching.

## Control flow
Probe-time matching selects an entry from `spansion_nor_parts`; then generic SPI NOR parsing invokes relevant fixup callbacks. Cypress T-family callbacks set the 4-byte mode handler, determine current address mode, patch erase/program/read capabilities, initialize page size from CFR3, and install volatile quad or octal DTR operations. Runtime readiness checks call either `spansion_nor_sr_ready_and_clear()` or `cypress_nor_sr_ready_and_clear()`, which inspect status, clear P/E errors, write-disable after failures, and return ready/error state.

## Dependencies
The file depends on generic SPI NOR core definitions from `core.h` and public MTD SPI NOR definitions. It uses `spi_nor_read_any_reg()`, `spi_nor_write_any_volatile_reg()`, `spi_nor_read_sr()`, `spi_nor_set_pp_settings()`, `spi_nor_read_id()`, `spi_mem_exec_op()`, and device-managed allocation.

## Integration points
The manufacturer object is consumed by the SPI NOR core manufacturer registry. Fixups mutate `struct spi_nor_flash_parameter` fields used later by read, program, erase, locking, and readiness paths. The status-clear ready callbacks integrate with wait loops through `params->ready`; octal DTR setup integrates through `params->set_octal_dtr`; 4-byte address mode integrates through `params->set_4byte_addr_mode`.

## Risks
Address-mode detection is sensitive because a wrong 3-byte/4-byte state can redirect all subsequent register and memory operations. Octal-DTR enable/disable relies on ID readback for safety; failures must abort before the bus protocol is assumed switched. ECC granularity is enforced by setting `writesize = 16`, so callers that rely on byte programming can become invalid for affected parts. Incorrect SFDP overrides can misrepresent die count, erase opcodes, or page size.

## Test/build signals
Compile coverage comes from building the SPI NOR core with this manufacturer enabled. Runtime signals include successful JEDEC ID matching, absence of readback errors after volatile register writes, ready callbacks returning `1`, and correct MTD geometry/page size. Failures appear as `-EIO`, `-EINVAL`, `-EOPNOTSUPP`, or debug/error logs around SR clearing, ID readback, and volatile register access.
