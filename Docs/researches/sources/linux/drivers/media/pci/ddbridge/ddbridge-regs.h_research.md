# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-regs.h

## Purpose
`ddbridge-regs.h` defines register offsets and bit masks for DDBridge SPI, GPIO, interrupt, temperature monitor, I2C, DMA, CI, and LNB hardware blocks.

## Important APIs/Data Structures
The header provides macro constants such as `SPI_CONTROL`, `GPIO_OUTPUT`, `BOARD_CONTROL`, `INTERRUPT_ENABLE`, `INTERRUPT_STATUS`, `TEMPMON_CONTROL`, `I2C_COMMAND`, `DMA_BASE_WRITE`, `TS_CONTROL(io)`, `DMA_BUFFER_CONTROL(dma)`, `CI_CONTROL(i)`, and `LNB_CONTROL(i)`. It also defines masks for CI state and LNB commands.

## Control Flow
There is no executable flow. Macros expand to register addresses based on I/O object or channel number and are used by implementation files for MMIO reads/writes.

## Dependencies
The header uses `BIT_ULL` through included kernel headers in includers. It does not include other driver headers itself.

## Integration Points
`ddbridge-core.c` uses DMA, interrupt, SPI, GPIO, temperature, CI, and board control macros. `ddbridge-i2c.c` uses I2C controller macros. `ddbridge-max.c` uses LNB macros. `ddbridge-main.c` uses interrupt and DMA base macros.

## Risks
Wrong offsets or masks can cause writes to incorrect hardware blocks. Some macros assume DDBridge register map compatibility with the Octopus-style map. CI and LNB regions overlap in base values but are used for different board types, so caller context matters.

## Test/Build Signals
Build validates macro names through users. Runtime evidence is correct device initialization, interrupt behavior, I2C transfers, CI/LNB operation, and no register read failure logs.
