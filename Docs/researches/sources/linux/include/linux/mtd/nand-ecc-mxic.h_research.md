# Research: sources/linux/include/linux/mtd/nand-ecc-mxic.h

## Purpose
Declares the Macronix pipelined NAND ECC engine hooks used with SPI/NAND host controllers.

## Important APIs/data structures
When `CONFIG_MTD_NAND_ECC_MXIC` is enabled, APIs expose `mxic_ecc_get_pipelined_ops()`, `mxic_ecc_get_pipelined_engine()`, `mxic_ecc_put_pipelined_engine()`, and `mxic_ecc_process_data_pipelined()`. Disabled configurations provide inline stubs returning `NULL`, no-op, or `-EOPNOTSUPP`.

Local declaration scan: 1 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `mxic_ecc_engine`, `nand_ecc_engine`.

## Control flow
A controller retrieves a pipelined engine from a platform SPI device, binds its ops into NAND ECC handling, processes page data and OOB through the engine, and releases it at teardown.

## Dependencies
Includes `linux/errno.h` and `linux/platform_device.h`, plus `linux/mtd/nand.h` for `struct nand_ecc_engine` and `struct nand_page_io_req`. Direct include scan: `<linux/platform_device.h>`, `<linux/device.h>`.

## Integration points
Integrates Macronix hardware ECC with the generic NAND ECC engine abstraction, particularly where ECC is performed on the transfer path rather than as a separate software pass.

## Risks
Pipelined engines can affect bad-block markers and raw access semantics. Stubbed builds must be handled by callers without dereferencing `NULL` ops or engines.

## Test/build signals
Compile both enabled and disabled configurations. Runtime signals include successful engine acquisition, corrected page reads, proper OOB handling, and graceful fallback when the engine is unavailable.
