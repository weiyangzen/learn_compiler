# Research: sources/linux/drivers/mmc/core/sdio_ops.c

## Purpose
`sdio_ops.c` implements low-level SDIO protocol operations: CMD5 operation-condition probing, CMD52 direct register I/O, CMD53 extended I/O transfers, and SDIO soft reset.

## Important APIs/data structures
The primary functions are `mmc_send_io_op_cond()`, `mmc_io_rw_direct()`, `mmc_io_rw_extended()`, and `sdio_reset()`. Internal helper `mmc_io_rw_direct_host()` supports function-0 access before a `struct mmc_card` exists. Requests use `struct mmc_command`, `struct mmc_request`, `struct mmc_data`, scatterlists, and optional multi-entry `sg_table` allocation.

## Control flow
`mmc_send_io_op_cond()` loops CMD5 until the card busy bit is set or a timeout/retry count expires. CMD52 builds read/write arguments, validates function number and 17-bit address, submits the command, and maps R5 error bits to errno. CMD53 builds byte/block mode transfers, splits the buffer into scatterlist entries based on host segment size, waits for the request, maps command/data/R5 errors, and calls pre/post request hooks.

## Dependencies
The file depends on MMC core command/request submission, SDIO command definitions, scatterlist allocation, host limits, SPI/native response differences, and data timeout helpers.

## Integration points
Higher-level SDIO code in `sdio.c`, `sdio_io.c`, `sdio_cis.c`, and `sdio_irq.c` depends on these primitives for all CCCR/FBR/function-space accesses. `sdio_reset()` is used during pre-initialization and software reset flows.

## Risks
CMD53 buffer segmentation must honor `host->max_seg_size`; allocation failure returns `-ENOMEM`. Byte-mode transfer encoding treats a 512-byte byte-mode size specially as zero. R5 error handling differs for SPI. Passing invalid function numbers or out-of-range addresses is rejected early.

## Test/build signals
Compile `sdio_ops.o`. Runtime signals include successful CMD5 OCR reads, reliable CCCR/FBR CMD52 access, CMD53 transfers across host segment boundaries, correct errno mapping for invalid function/address tests, and successful SDIO reset during reinit.
