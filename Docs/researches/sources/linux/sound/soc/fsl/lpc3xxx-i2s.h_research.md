# Research: sources/linux/sound/soc/fsl/lpc3xxx-i2s.h

## Purpose
`lpc3xxx-i2s.h` defines the private state and register constants for the LPC32xx/LPC3xxx I2S DAI and its PCM companion. It is the shared header between the I2S controller driver and DMAengine PCM registration.

## Important APIs/Data Structures
- `struct lpc3xxx_i2s_info` stores device, clock, lock, regmap, stream flags, base clock rate, requested frequency, and TX/RX DMA config.
- `lpc3xxx_pcm_register()` is declared for the I2S probe path.
- Register offsets define DAO, DAI, FIFOs, status, DMA, IRQ, and rate registers.
- Bitfield macros encode word width, mono, stop/reset, word-select half period, DMA enable/depth, and IRQ enable/depth fields.

## Control Flow
The header contains no executable flow. The I2S driver uses the register constants during startup, hw_params, trigger, and shutdown; the PCM driver uses the function declaration to register DMAengine PCM.

## Dependencies
- Includes `linux/bitfield.h`, `linux/types.h`, and `linux/regmap.h`.
- Struct fields reference ASoC DMAengine types supplied by including C files.

## Integration Points
- Bridges `lpc3xxx-i2s.c` and `lpc3xxx-pcm.c`.
- Provides stable register definitions for regmap operations.

## Risks
- Some comments mention DMA0/DMA1 inconsistently, so users must verify hardware channel meaning in code paths.
- FIELD_PREP masks are literal constants; invalid values can be truncated silently.

## Test/Build Signals
- Build signal is successful compilation of both LPC3xxx I2S and PCM source files.
- Runtime signal is correct TX/RX FIFO DMA behavior and stop/reset bit handling through the DAI driver.
