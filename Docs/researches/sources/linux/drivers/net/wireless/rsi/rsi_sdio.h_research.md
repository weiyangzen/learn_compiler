# Research: sources/linux/drivers/net/wireless/rsi/rsi_sdio.h

## Purpose
`rsi_sdio.h` is the RSI SDIO transport interface definition. It names SDIO registers, interrupt types, buffer status bits, device private state, and SDIO read/write helper prototypes.

## Important APIs/Data Structures
`enum sdio_interrupt_type` classifies buffer availability, firmware assert, MSDU pending, and unknown interrupts. `struct receive_info` records interrupt and buffer pressure counters. `struct rsi_91x_sdiodev` stores the SDIO function, IRQ thread, receive state, block size, previous descriptors, aligned packet buffer, and driver RX thread.

## Control Flow
The SDIO implementation initializes slave registers, reads interrupt status, maps raw bits with `RSI_GET_SDIO_INTERRUPT_TYPE`, acknowledges interrupt bits, checks buffer availability before TX, and uses host-interface packet reads/writes to move frames between the SDIO function and core RSI queues.

## Dependencies
It includes MMC/SDIO kernel headers plus `rsi_main.h`. The API depends on `struct rsi_hw`, `struct rsi_common`, and RSI thread abstractions from the broader driver.

## Integration Points
This file binds the SDIO bus layer to firmware boot, RX interrupt processing, TX buffer accounting, and the core RSI RX thread. The register constants are also needed during firmware reset/release operations.

## Risks
Incorrect register addresses, interrupt acknowledgement, or block sizing can cause lost interrupts, stalled TX, or buffer overruns. The aligned `pktbuffer` is transport-critical. External code must preserve function-1 assumptions and master-access MS-word setup before indirect accesses.

## Test/Build Signals
Signals include successful SDIO driver compilation, probe on supported RSI SDIO hardware, firmware boot over SDIO, interrupt storm/quiet handling, buffer-full recovery, RX/TX throughput, and firmware assert interrupt reporting.
