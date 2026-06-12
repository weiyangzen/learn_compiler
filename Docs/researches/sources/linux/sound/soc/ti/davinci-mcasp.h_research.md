# Research: sources/linux/sound/soc/ti/davinci-mcasp.h

## Purpose
This header defines McASP register offsets, bit fields, mode constants, clock IDs, and divider IDs used by the TI McASP ASoC driver.

## Important APIs/data structures
The file enumerates global, TX, RX, serializer, DIT, FIFO, event, and GPIO-style register offsets. Bit macros cover pin direction/function bits, DIT enable/status bits, TX/RX format rotation and sample size, frame sync polarity/duration/mode, ACLK/AHCLK controls, serializer mode/drive state, global reset bits, XRUN event bits, FIFO controls, and mute sources. Public clock IDs include `MCASP_CLK_HCLK_AHCLK`, `MCASP_CLK_HCLK_AUXCLK`, and TX/RX-only variants. Divider IDs include AUXCLK, BCLK, BCLK/FS ratio, and TX/RX-only variants.

## Control flow
The header has no runtime flow. `davinci-mcasp.c` uses the constants during format setup, sysclk/divider setup, hw_params, trigger start/stop, IRQ handling, GPIO pin control, DMA address calculation, and PM context restore.

## Dependencies
It relies on the `BIT()` macro being available from included kernel headers in consumers. It does not define `struct davinci_mcasp_pdata`; that platform-data type is included by the C file from platform headers.

## Integration points
Machine drivers use the clock and divider IDs through `snd_soc_dai_set_sysclk()` and `snd_soc_dai_set_clkdiv()`. The implementation uses register macros to support multiple McASP IP versions and operation modes.

## Risks
These macros are hardware ABI. Incorrect offsets or bit masks can damage clocking, serializer direction, DMA event generation, or GPIO behavior. Several macros shift caller-provided values without validation, so implementation code must bound-check slot counts, widths, and dividers.

## Test/build signals
Compilation of `davinci-mcasp.c` validates symbol availability. Runtime validation comes from register programming under playback, capture, DIT, GPIO, and PM paths. Tests should include register tracing or hardware validation for clock polarity, frame sync, serializer modes, FIFO events, and IEC958/DIT registers.
