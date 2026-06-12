# Research: sources/linux/drivers/mtd/nand/raw/lpc32xx_slc.c

## Purpose
This file implements the NXP LPC32xx SLC NAND controller driver. It uses DMA-assisted syndrome-style hardware ECC for data transfers, legacy raw NAND command hooks for basic operations, and MTD registration for one NAND chip.

## Important APIs/Data Structures
`struct lpc32xx_nand_cfg_slc` stores SLC timing parameters and optional partitions. `struct lpc32xx_nand_host` owns the embedded `nand_chip`, platform data, clock, WP GPIO, register base, timing config, DMA channel, DMA slave config, scatterlist, ECC buffer, data buffer, and controller DMA address.

Important callbacks include `lpc32xx_nand_cmd_ctrl()`, `lpc32xx_nand_device_ready()`, `lpc32xx_nand_read_byte()`, `lpc32xx_nand_read_buf()`, `lpc32xx_nand_write_buf()`, `lpc32xx_nand_read_page_syndrome()`, `lpc32xx_nand_write_page_syndrome()`, raw syndrome read/write variants, OOB syndrome callbacks, and `lpc32xx_nand_attach_chip()`.

## Control Flow
Probe maps the controller resource, parses required timing values, obtains optional WP GPIO and clock, installs legacy I/O callbacks, resets/configures the SLC controller, allocates a combined DMA data/ECC buffer, requests a DMA channel, scans one NAND chip through the dummy-controller attach callback, and registers the MTD device.

Syndrome page reads issue a NAND read command, call `lpc32xx_xfer()` to DMA data while hardware computes ECC, read OOB through the FIFO path, convert hardware ECC words into NAND spare format with `lpc32xx_slc_ecc_copy()`, and call `rawnand_sw_hamming_correct` for each 256-byte step. Syndrome writes DMA outbound data while collecting ECC, copy converted ECC into OOB, write the full OOB area, and finish the program operation. Raw reads/writes bypass ECC and use FIFO buffer callbacks.

## Dependencies
The file depends on raw NAND legacy hooks, MTD, OF properties, clocks, GPIO descriptors, DMAEngine, DMA mapping, scatterlists, and Hamming correction from the raw NAND layer. Platform data can provide a fallback DMA filter if named DMA channel lookup fails.

## Integration Points
The compatible string is `nxp,lpc3220-slc`. Attach sets `NAND_ECC_PLACEMENT_INTERLEAVED`, `ecc.size=256`, `ecc.strength=1`, `ecc.bytes=3`, and installs hardware-assisted syndrome callbacks. Small-page NAND gets a custom OOB layout and BBT descriptors to avoid overlapping ECC bytes.

## Risks
DMA setup is mandatory for probe, so systems without a usable `rx-tx` DMA channel or platform-data fallback fail. `lpc32xx_xmit_dma()` waits for completion but does not check for timeout before returning success. `lpc32xx_nand_remove()` appears to clear `SLCCFG_CE_LOW` through `SLC_CTRL` rather than `SLC_CFG`, which may not force CE high as intended. Required timing properties are all-or-nothing; missing values reject probe.

## Test/Build Signals
Build with DMAEngine, raw NAND, and PM paths. Runtime tests should cover small-page and large-page OOB layouts, DMA page read/write, Hamming correction statistics, raw read/write paths, OOB-only operations, DMA timeout/failure behavior, suspend/resume clock and WP handling, and MTD registration as `nxp_lpc3220_slc`.
