# Research: sources/linux/drivers/mmc/core/sdio_io.c

## Purpose
`sdio_io.c` provides exported SDIO function-driver I/O APIs: host claiming, function enable/disable, block-size setup, byte/word/long reads and writes, FIFO/memory transfers, function-0 access, PM flag negotiation, and retuning controls.

## Important APIs/data structures
Key exports include `sdio_claim_host()`, `sdio_release_host()`, `sdio_enable_func()`, `sdio_disable_func()`, `sdio_set_block_size()`, `sdio_align_size()`, `sdio_readb()`, `sdio_writeb()`, `sdio_writeb_readb()`, `sdio_memcpy_fromio()`, `sdio_memcpy_toio()`, `sdio_readsb()`, `sdio_writesb()`, `sdio_readw()`, `sdio_writew()`, `sdio_readl()`, `sdio_writel()`, `sdio_f0_readb()`, `sdio_f0_writeb()`, `sdio_get_host_pm_caps()`, `sdio_set_host_pm_flags()`, and retune helpers.

## Control flow
Function enable writes CCCR IOEx, then polls IORx until the function is ready or `enable_timeout` expires. Transfer helpers use `sdio_io_rw_ext_helper()` to split arbitrary sizes into CMD53 block-mode and byte-mode requests based on current block size, host limits, and card quirks. Scalar 16/32-bit access uses each function's DMA-aligned `tmpbuf`.

## Dependencies
The file depends on `mmc_io_rw_direct()` and `mmc_io_rw_extended()` from `sdio_ops.c`, MMC host/card state, SDIO CCCR/FBR definitions, retuning helpers, and function structures initialized by `sdio_bus.c`.

## Integration points
This is the main API surface used by SDIO client drivers such as `sdio_uart.c`. It coordinates with runtime/system PM via host PM capability flags and with host retuning during sensitive SDIO operations.

## Risks
Drivers must claim the host around groups of operations when required. Transfer sizing depends on card quirks such as broken 512-byte byte mode and host segment limits. `sdio_f0_writeb()` restricts writes to vendor CCCR space unless a lenient quirk is present. The listed source shows an apparent extra `{` at the start of `sdio_writew()`, which is a build-risk signal.

## Test/build signals
Compile `sdio_io.o` and build at least one SDIO function driver. Runtime tests should cover enable/disable, CMD52 byte access, CMD53 memory and FIFO transfers with multi-block and byte-mode sizes, function-0 access rejection/allowance, PM flag validation, and retune hold/release sequences.
