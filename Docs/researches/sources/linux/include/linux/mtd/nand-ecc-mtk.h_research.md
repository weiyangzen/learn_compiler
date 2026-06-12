# Research: sources/linux/include/linux/mtd/nand-ecc-mtk.h

## Purpose
Declares the MediaTek NAND ECC engine interface used by NAND controller drivers.

## Important APIs/data structures
`enum mtk_ecc_mode` selects DMA or NFI mode; `enum mtk_ecc_operation` selects encode or decode. `struct mtk_ecc_stats` reports corrected-bit counts and failed sectors. `struct mtk_ecc_config` describes operation mode, address, strength, sectors, length, OOB bytes, and operation. APIs include encode, stats, wait, enable/disable, strength adjustment, OF lookup, and release.

Local declaration scan: 1 macros, 5 struct declarations, 4 enum declarations. Notable declarations include structs `device_node`, `mtk_ecc`, `mtk_ecc_stats`, `mtk_ecc_config`, `mtk_ecc`; enums `mtk_ecc_mode`, `mtk_ecc_operation`, `mtk_ecc_operation`, `mtk_ecc_mode`.

## Control flow
A NAND controller obtains an ECC engine from a device tree node, fills `mtk_ecc_config`, enables the engine for encode/decode, waits for completion, reads stats on decode, and disables/releases the engine during teardown.

## Dependencies
Uses `linux/types.h` and forward-declared `struct device_node`/`struct mtk_ecc`; callers also coordinate with NAND core ECC configuration from other headers. Direct include scan: `<linux/types.h>`.

## Integration points
Connects MediaTek raw NAND controllers to a shared hardware ECC block and the generic NAND ECC requirements model.

## Risks
Config fields must match controller DMA/NFI layout and NAND ECC step geometry. Strength adjustment can change the requested ECC parameters and must stay within OOB capacity.

## Test/build signals
Build signals include MediaTek NAND and ECC driver compilation. Runtime signals include successful OF lookup, encode/decode completion, sane correction statistics, and no uncorrectable errors on known-good test data.
