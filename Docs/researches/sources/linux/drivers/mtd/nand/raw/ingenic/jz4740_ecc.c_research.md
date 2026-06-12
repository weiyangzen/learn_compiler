# Research: sources/linux/drivers/mtd/nand/raw/ingenic/jz4740_ecc.c

## Purpose
This file implements the Ingenic JZ4740 Reed-Solomon-style ECC controller as an Ingenic ECC engine. It provides hardware ECC calculation and correction callbacks for the common Ingenic NAND stack.

## Important APIs/Data Structures
Key registers are `JZ_REG_NAND_ECC_CTRL`, `JZ_REG_NAND_DATA`, `JZ_REG_NAND_PAR0..2`, `JZ_REG_NAND_IRQ_STAT`, and `JZ_REG_NAND_ERR(x)`. Control/status bits select reset, enable, encoding, parity-ready, encode-finish, decode-finish, uncorrectable error, and error count. `empty_block_ecc` holds the hardware parity pattern for all-0xff data.

The operation table `jz4740_ecc_ops` provides `jz4740_ecc_disable()`, `jz4740_ecc_calculate()`, and `jz4740_ecc_correct()`.

## Control Flow
`jz4740_ecc_reset()` clears interrupt status, resets and enables the ECC controller, selects RS mode, and sets or clears encoding mode. Calculation resets for encoding, waits for `JZ_NAND_STATUS_ENC_FINISH`, disables the controller, reads `params->bytes` parity bytes, and replaces the known empty-block ECC pattern with all `0xff` bytes. Correction resets for decoding, writes stored ECC bytes to the parity registers, marks parity ready, waits for decode completion, disables the controller, returns `-EBADMSG` on uncorrectable status, and otherwise uses reported error records to update data with `jz_nand_correct_data()`.

## Dependencies
The file depends on the common `ingenic_ecc_probe()` helper, the local Ingenic ECC structures, memory-mapped I/O, platform OF matching, and module registration. Unlike the BCH engines, it uses a simple decrementing polling loop rather than the kernel iopoll helpers.

## Integration Points
The OF compatible string is `ingenic,jz4740-ecc`, and its match data is the ECC ops table. The main Ingenic NAND driver knows JZ4740 has an OOB-first layout and installs `nand_read_page_hwecc_oob_first` for this SoC when hardware ECC is used.

## Risks
The polling loop has a hard-coded iteration count and no explicit delay, so behavior is CPU-speed dependent. `jz4740_ecc_calculate()` assumes `params->bytes` fits the available parity register byte range. Correction only applies errors with indices inside `params->size`; errors outside the data range are ignored. The empty-block ECC substitution is important for subpage writes and should not be changed without flash-format compatibility review.

## Test/Build Signals
Build signals are successful module creation for `jz4740-ecc` and shared symbol resolution to `ingenic_ecc_probe()`. Runtime tests should cover all-0xff pages, normal ECC generation, correctable multi-error pages, uncorrectable decode status, and compatibility with the JZ4740 OOB-first read path in the NAND controller.
