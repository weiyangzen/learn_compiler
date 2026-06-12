# Research: sources/linux/drivers/mtd/nand/raw/lpc32xx_mlc.c

## Purpose
This file implements the NXP LPC32xx MLC NAND controller driver. The controller performs automatic ECC decode on reads and automatic ECC encode on writes, supports tested 2 KiB and 4 KiB page sizes, and registers a legacy raw NAND controller using hardware ECC.

## Important APIs/Data Structures
`struct lpc32xx_nand_cfg_mlc` stores timing values parsed from device tree plus partition pointers. `struct lpc32xx_nand_host` owns the embedded `nand_chip`, platform data, clock, WP GPIO, register base, IRQ, timing config, completions for NAND/controller/DMA readiness, DMA resources, temporary buffers, and calculated `mlcsubpages`.

Important callbacks are `lpc32xx_nand_cmd_ctrl()`, `lpc32xx_nand_device_ready()`, `lpc32xx_waitfunc()`, `lpc32xx_read_page()`, `lpc32xx_write_page_lowlevel()`, `lpc32xx_read_oob()`, `lpc32xx_write_oob()`, and `lpc32xx_nand_attach_chip()`.

## Control Flow
Probe maps controller registers, parses required timing properties, obtains an optional WP GPIO, gets and enables the clock, installs legacy NAND command and ready callbacks, initializes the MLC controller timing and IRQ mask, optionally configures DMA, requests the controller IRQ, scans one NAND chip, sets the MTD name, and registers it.

Reads issue a page-read operation, then for each 512-byte subpage start auto-decode, wait for controller readiness, inspect ECC status, read 512 data bytes and 16 spare bytes from the internal buffer through either DMA or programmed I/O, and accumulate ECC statistics. Writes begin a page program, start ECC encode for each subpage, write 512 data bytes plus 6 OOB bytes to the controller buffer, trigger auto-encode, wait for controller readiness, and finish the program operation.

## Dependencies
The driver depends on raw NAND legacy hooks, MTD, OF timing properties, clocks, GPIO descriptors, platform IRQs, completions, DMAEngine, DMA mapping, and optional platform data DMA filters. It also uses flash BBT descriptors with absolute pages and no OOB markers.

## Integration Points
The compatible string is `nxp,lpc3220-mlc`. The NAND core invokes the attach callback through `legacy.dummy_controller.ops`; attach installs hardware ECC page/OOB callbacks and sets `ecc.size=512`, `ecc.strength=4`, and `ecc.bytes=10`. Suspend/resume gates the clock, controls write protect, and reinitializes the controller.

## Risks
`use_dma` is disabled by default because comments document that DMA can be slower than programmed I/O for 512-byte transfers. `lpc32xx_write_oob()` intentionally does nothing because standalone OOB writes conflict with automatic ECC decode. The code uses high-memory checks and local buffers for DMA, which is fragile if buffer ownership assumptions change. Timing properties are required; missing any one rejects probe. The absolute BBT page descriptors are highly device-layout-specific.

## Test/Build Signals
Build with and without DMA support and with PM callbacks. Runtime signals include successful parsing of all `nxp,*` timing properties, IRQ completions for NAND and controller ready, page read/write with ECC statistics, read-OOB via full-page read, rejected or no-op standalone OOB writes, suspend/resume reinitialization, and MTD registration under `lpc32xx_mlc`.
