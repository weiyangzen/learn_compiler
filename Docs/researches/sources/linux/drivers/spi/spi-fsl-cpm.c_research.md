# Research: sources/linux/drivers/spi/spi-fsl-cpm.c

## Purpose
`spi-fsl-cpm.c` implements CPM/QE buffer-descriptor support for the legacy Freescale MPC8xxx SPI driver. It is an auxiliary transfer engine used by `spi-fsl-spi.c` when platform data or device tree selects CPM/QE mode.

## Important APIs/Data Structures
The exported functions are `fsl_spi_cpm_reinit_txrx()`, `fsl_spi_cpm_bufs()`, `fsl_spi_cpm_bufs_complete()`, `fsl_spi_cpm_irq()`, `fsl_spi_cpm_init()`, and `fsl_spi_cpm_free()`. They operate on `struct mpc8xxx_spi` from `spi-fsl-lib.h`, especially CPM parameter RAM (`pram`), TX/RX buffer descriptors, DMA addresses, dummy DMA buffers, transfer count, and `xfer_in_progress`.

## Control Flow
Initialization returns immediately outside CPM mode. In CPM/QE mode it allocates a shared dummy RX buffer, determines QE subblock if applicable, maps or allocates parameter RAM, allocates two MURAM buffer descriptors, maps dummy TX and RX DMA buffers, initializes parameter RAM fields, and stores BD addresses. Transfer setup chooses real or dummy DMA buffers for absent TX/RX, maps buffers, handles 16-bit TX byte-order conversion, enables RXB interrupts, stores the active transfer, sets count, and starts the first BD chunk. Interrupt handling reads completed RX BD length, clears events, subtracts from count, restarts another chunk if needed, or completes the transfer. Completion unmaps DMA and fixes 16-bit RX byte order.

## Dependencies
The file depends on CPM/QE headers, MURAM allocation, DMA mapping, OF address properties, platform devices, and the shared FSL SPI headers. Real implementations are only available under `CONFIG_FSL_SOC`; the header provides stubs otherwise.

## Integration Points
`spi-fsl-spi.c` calls these functions from setup, transfer, interrupt, and teardown paths when `SPI_CPM_MODE` is set. The code also uses `struct fsl_spi_reg` from `spi-fsl-spi.h` to start transfers and clear events.

## Risks
The code is architecture- and SoC-specific, with different CPM1, CPM2, and QE parameter RAM allocation paths. DMA mapping of converted 16-bit TX data allocates temporary memory but the file does not visibly free that converted buffer in completion, which is a point to audit in surrounding history. Transfers are chunked to `PAGE_SIZE`, so BD restart logic must be correct. Dummy buffer reference counting is global and must remain balanced across probe/remove failures.

## Test/Build Signals
Build coverage needs `CONFIG_FSL_SOC` plus CPM/QE variants. Runtime signals include successful parameter RAM and BD allocation, no `"can't allocate spi parameter ram"` or DMA mapping errors, and completion of transfers larger than `SPI_MRBLR`. Tests should cover CPM1, CPM2, QE, TX-only, RX-only, full duplex, 16-bit transfers, and cleanup after probe failure.
