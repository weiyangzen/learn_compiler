# Research: sources/linux/drivers/spi/spi-mxic.c

## Purpose

This file implements the Macronix MX25F0A SPI controller driver. It supports ordinary SPI transfers, SPI-MEM operations with SDR/DTR and up to octal bus widths, direct-mapped memory reads/writes, and optional pipelined NAND ECC integration through the Macronix ECC engine.

## Important APIs/Data Structures

`struct mxic_spi` stores device and clock handles, register base, current speed, optional linear direct-map resource, and ECC bridge state. SPI-MEM hooks are `mxic_spi_mem_ops`, with operation support checks, direct-map create/read/write, and `exec_op`. `mxic_spi_mem_caps` advertises DTR, ECC, swap16, and per-operation frequency support.

Key helpers include `mxic_spi_clk_setup()`, `mxic_spi_set_freq()`, `mxic_spi_hw_init()`, `mxic_spi_prep_hc_cfg()`, `mxic_spi_mem_prep_op_cfg()`, and `mxic_spi_data_xfer()`. The regular SPI hooks are `mxic_spi_set_cs()` and `mxic_spi_transfer_one()`. ECC wrapping is handled through `mxic_spi_mem_ecc_engine_pipelined_ops`.

## Control Flow

Probe allocates a SPI host, gets `ps_clk`, `send_clk`, and `send_dly_clk`, maps named `regs`, optionally maps a `dirmap` memory resource, enables runtime PM, sets SPI-MEM hooks/caps and regular transfer hooks, initializes controller registers, optionally registers the pipelined ECC engine, and registers the SPI controller.

For SPI-MEM `exec_op`, the driver adjusts clock frequency to `op->max_freq`, programs host configuration and manual chip-select mode, enables the controller, programs per-chip-select operation format, asserts CS, sends command bytes, address bytes, dummy cycles, and data through `mxic_spi_data_xfer()`, then deasserts CS and disables the controller. `mxic_spi_data_xfer()` polls TX empty/RX not empty and moves data in chunks up to four bytes.

Direct-map reads and writes program linear read/write configuration, address, range, and linear mode control. They then either call the pipelined ECC engine for ECC-tagged NAND page operations or copy through the mapped IO window, clear/disable linear mode, and poll for disable completion.

Regular SPI transfers select bus width from SPI mode flags, reject asymmetric full-duplex dual/quad cases, program the operation register, use `mxic_spi_data_xfer()`, and finalize the transfer.

## Dependencies

The driver depends on SPI/SPI-MEM, platform OF probing, common clocks including phase/rate control, runtime PM, MMIO polling, optional direct-map IO memory resources, and the Macronix ECC helper APIs exposed by the NAND/ECC subsystem.

## Integration Points

It matches `mxicy,mx25f0a-spi`. The controller exposes one chip select, normal SPI mode bits for CPOL/CPHA plus dual/quad/octal TX/RX, and SPI-MEM DTR/ECC/swap16/per-op-frequency capabilities. If the MXIC pipelined ECC engine is available, it registers an on-host NAND ECC engine and routes ECC direct-map reads/writes through `mxic_ecc_process_data_pipelined()`.

## Risks

Clock changes disable and re-enable clocks around every new frequency, so PM and clock-tree errors can directly affect transfers. `mxic_spi_mem_supports_op()` permits up to 8-bit bus widths and seven address bytes, but actual direct-map address ranges are capped to 32-bit offsets. Direct-map ECC paths ignore the caller buffer and operate against the mapped linear DMA address, so they depend on tight coordination with the ECC engine. Manual transfers use polling with one-second timeouts and no IRQ recovery. Optional ECC probe treats `-EPROBE_DEFER` specially but otherwise continues without ECC, so runtime behavior differs by platform.

## Test/Build Signals

Build requires SPI-MEM, platform OF, clock APIs, runtime PM, and optional MXIC ECC symbols. Runtime signals include successful mapping of `regs` and optional `dirmap`, stable clock phase/rate programming, direct-map reads/writes returning lengths and clearing `INT_LRD_DIS`/`INT_LWR_DIS`, regular transfers finalizing, and ECC registration or clean fallback when no pipelined ECC engine exists.
