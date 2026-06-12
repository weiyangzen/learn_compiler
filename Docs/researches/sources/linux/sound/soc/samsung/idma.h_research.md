# Research: sources/linux/sound/soc/samsung/idma.h

## Purpose
This header declares the Samsung I2S internal DMA initialization API and constants shared between `i2s.c` and `idma.c`.

## Important APIs/data structures
The exported API is `idma_reg_addr_init(void __iomem *regs, dma_addr_t addr)`, which supplies the IDMA component with the I2S register base and low-power TX buffer address. Constants include `LPAM_DMA_STOP`, `LPAM_DMA_START`, `MAX_IDMA_PERIOD`, and `MAX_IDMA_BUFFER`.

## Control flow
The header has no runtime flow. The I2S driver calls the initializer during DAI probe when the hardware variant supports IDMA; the IDMA component later uses the stored global state in PCM callbacks.

## Dependencies
The declaration uses `void __iomem *` and `dma_addr_t`, so including C files must have suitable kernel type definitions available.

## Integration points
`i2s.c` includes this header to initialize IDMA. `idma.c` includes it for command and size constants.

## Risks
The API initializes global IDMA state rather than per-device state, limiting safe multi-controller use. The max buffer and period constants constrain ALSA hardware parameters and must match hardware capacity.

## Test/build signals
Compile/link success verifies `idma_reg_addr_init` declaration and export consistency. Runtime validation is secondary I2S playback using IDMA without period interrupt or mmap failures.
