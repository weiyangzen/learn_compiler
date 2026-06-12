# Research: sources/linux/drivers/i2c/busses/i2c-stm32.c

## Purpose
This file provides shared DMA helper functions for STM32 I2C bus drivers. It is not itself an adapter driver; it centralizes DMA channel allocation, slave configuration, release, mapping, descriptor preparation, callback wiring, and submission for STM32 I2C implementations such as the STM32F7 driver.

## Important APIs and Data Structures
The central data structure is `struct stm32_i2c_dma`, declared in `i2c-stm32.h`, with TX/RX DMA channels, the currently used channel, mapped DMA address, length, transfer/data directions, and a completion. The public helper APIs are `stm32_i2c_dma_request`, `stm32_i2c_dma_free`, and `stm32_i2c_prep_dma_xfer`.

`stm32_i2c_dma_request` configures a `tx` channel as memory-to-device using `phy_addr + txdr_offset` and an `rx` channel as device-to-memory using `phy_addr + rxdr_offset`, both with one-byte bus width and burst of 1.

## Control Flow
DMA request allocates the helper structure with devres, requests the TX channel, configures it, requests the RX channel, configures it, initializes completion, and returns the DMA object. On any failure it releases already-acquired channels and frees the allocation.

`stm32_i2c_prep_dma_xfer` chooses RX or TX channel based on the `rd_wr` argument, maps the message buffer with the correct DMA direction, prepares a single slave descriptor with interrupt completion, reinitializes the completion, assigns the callback and parameter, submits the descriptor, and starts the channel. Descriptor or submit failure unmaps the buffer and returns an error.

## Dependencies
The helper depends on Linux DMAengine, DMA mapping APIs, completions, and device-managed memory. It expects channel names `tx` and `rx` in firmware data and physical I2C register addresses supplied by the caller.

## Integration Points
The STM32F7 driver calls `stm32_i2c_dma_request` during probe, `stm32_i2c_prep_dma_xfer` before eligible master/SMBus transfers, and `stm32_i2c_dma_free` during cleanup. The callback is caller-supplied, so register-side DMA request disable and buffer handoff are owned by the bus-specific driver.

## Risks
Both TX and RX channels are required for DMA to be considered available; a missing optional channel makes request fail and callers must handle `-ENODEV` as fallback. Mapping uses the original buffer address passed by the caller, so callers must ensure DMA-safe buffers and lifetime. Error paths unmap only after mapping succeeds; callers are responsible for unmapping on successful completion. One-byte bus width/burst is fixed and must match STM32 I2C register semantics.

## Test and Build Signals
Build signals include DMAengine and DMA mapping declarations from `i2c-stm32.h`. Runtime evidence includes probe logs naming TX/RX DMA channels, successful fallback when channels are absent, DMA write and read transfers completing callbacks, and clean release without channel leaks during driver removal or probe failure.
