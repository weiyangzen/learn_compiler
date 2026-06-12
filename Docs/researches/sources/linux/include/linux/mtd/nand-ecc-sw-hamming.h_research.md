# Research: sources/linux/include/linux/mtd/nand-ecc-sw-hamming.h

## Purpose
Defines the software Hamming ECC context and entry points for NAND devices.

## Important APIs/data structures
`struct nand_ecc_sw_hamming_conf` stores ECC bytes per step, SM ordering flag, and optional ECC calculation table. APIs initialize/cleanup context, calculate ECC with generic or NAND-specific functions, and correct data using read/calculated ECC. Disabled builds provide inline stubs returning unsupported errors.

Local declaration scan: 1 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `nand_ecc_sw_hamming_conf`, `nand_ecc_req_tweak_ctx`.

## Control flow
NAND ECC setup initializes Hamming parameters, page writes calculate ECC, and page reads calculate/correct against stored ECC. Cleanup releases any table/context state at device removal.

## Dependencies
Includes `linux/mtd/nand.h` and depends on `CONFIG_MTD_NAND_ECC_SW_HAMMING` for real implementations. Direct include scan: `<linux/mtd/nand.h>`.

## Integration points
Used by raw NAND and generic NAND paths that select software Hamming, including devices requiring SmartMedia byte ordering.

## Risks
Byte ordering and step-size mismatches make ECC incompatible with existing media. Hamming handles limited correction, so callers must propagate uncorrectable results accurately.

## Test/build signals
Build with software Hamming enabled and disabled. Runtime signals include matching known ECC bytes, single-bit correction, multi-bit error detection, and successful reads of legacy SmartMedia-style layouts.
