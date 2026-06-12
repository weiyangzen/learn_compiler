# Research: sources/linux/drivers/i2c/busses/i2c-stm32.h

## Purpose
This header defines shared STM32 I2C types and DMA helper prototypes used by STM32 family I2C controller drivers. It provides a common speed enum and the DMA state container needed by the shared implementation in `i2c-stm32.c`.

## Important APIs and Data Structures
`enum stm32_i2c_speed` names standard, fast, and fast-plus speeds used by STM32 controller-specific drivers. `struct stm32_i2c_dma` stores TX and RX DMA channels, the active channel, mapped DMA buffer address/length, DMA transfer and mapping directions, and a completion used by callers to wait for DMA completion.

The declared functions are `stm32_i2c_dma_request`, `stm32_i2c_dma_free`, and `stm32_i2c_prep_dma_xfer`. The preparation function accepts device context, the DMA helper, read/write direction, length, CPU buffer, a DMA async callback, and callback parameter.

## Control Flow
The header has no executable flow, but it defines the contract: controller drivers request DMA once at probe, prepare a transfer per eligible I2C transaction, wait or react to the callback/completion, and free channels during teardown.

## Dependencies
It includes `linux/dma-direction.h`, `linux/dmaengine.h`, and `linux/dma-mapping.h`, so consumers inherit DMAengine and mapping API types. It also uses `struct completion` through the included kernel headers.

## Integration Points
The header is included by `i2c-stm32.c`, `i2c-stm32f4.c`, and `i2c-stm32f7.c`. The F7 driver is the primary integration point for the DMA helpers; the speed enum is shared across STM32 controller variants.

## Risks
Because this header exposes raw DMA channel and mapping state, controller drivers must maintain strict ownership: one active transfer, correct unmap direction, and no reuse after `stm32_i2c_dma_free`. The `rd_wr` boolean in `stm32_i2c_prep_dma_xfer` is easy to misuse unless callers consistently pass true for reads and false for writes.

## Test and Build Signals
Build signals are successful compilation of all STM32 I2C drivers including this header. Runtime signals are indirect: DMA channel request, preparation, completion, and cleanup behavior in drivers that include it.
