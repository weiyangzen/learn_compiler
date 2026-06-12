# Research: sources/linux/include/linux/mtd/nand-ecc-sw-bch.h

## Purpose
Defines the software BCH ECC context and entry points for generic NAND devices.

## Important APIs/data structures
`struct nand_ecc_sw_bch_conf` stores BCH private data, ECC bytes, and setup flags. APIs calculate and correct ECC, initialize and clean the NAND ECC context, and expose the software BCH engine when `CONFIG_MTD_NAND_ECC_SW_BCH` is enabled; disabled builds provide stubs returning `-ENOTSUPP` or `-EOPNOTSUPP`.

Local declaration scan: 1 macros, 4 struct declarations, 0 enum declarations. Notable declarations include structs `nand_ecc_sw_bch_conf`, `nand_ecc_req_tweak_ctx`, `bch_control`, `nand_ecc_engine`.

## Control flow
NAND ECC setup initializes the BCH context from the NAND geometry and user configuration. Page reads/writes call calculate/correct through ECC engine operations, then cleanup frees BCH state when the NAND device is removed.

## Dependencies
Includes `linux/mtd/nand.h`; enabled implementations depend on the kernel BCH library through implementation files, while this header only declares the interface. Direct include scan: `<linux/mtd/nand.h>`, `<linux/bch.h>`.

## Integration points
Used by generic NAND and raw NAND software ECC paths when BCH is selected as the ECC algorithm.

## Risks
BCH strength, step size, and ECC byte count must fit the OOB layout. Disabled stubs return different unsupported errors for different operations, so callers must check failures carefully.

## Test/build signals
Compile signals are BCH software ECC enabled/disabled builds. Runtime signals include ECC generation matching known vectors and correction limits matching configured strength.
