# Research: sources/linux/sound/soc/bcm/bcm63xx-i2s.h

## Purpose
This header defines BCM63XX Whistler I2S register offsets, bit masks, private driver state, and companion PCM platform function declarations shared by the BCM63XX I2S and PCM implementation files.

## Important APIs and Data Structures
- Register macros cover TX/RX config, interrupt control, descriptor FIFO addresses/lengths, master/slave mode bits, and misc pad loopback control.
- `I2S_DESC_FIFO_DEPTH` and interrupt/level masks describe descriptor FIFO behavior used by the PCM layer.
- `struct bcm_i2s_priv` stores device, I2S regmap, I2S clock, playback/capture substreams, and playback/capture DMA descriptor pointers.
- `bcm63xx_soc_platform_probe()` and `bcm63xx_soc_platform_remove()` are declared for the companion PCM platform file.

## Control Flow
There is no executable control flow in the header. The I2S driver uses the register macros to configure the hardware and stores shared state in `bcm_i2s_priv`; the PCM companion uses the same state and exported probe/remove contract.

## Dependencies
Users of this header need Linux device, regmap, clock, PCM substream, platform-device, and descriptor type declarations from surrounding includes. The header assumes the companion PCM file defines `struct i2s_dma_desc`.

## Integration Points
`bcm63xx-i2s-whistler.c` includes this header for all register definitions and private state. The Makefile builds the I2S file together with `bcm63xx-pcm-whistler.o`, which supplies the declared PCM platform functions.

## Risks
Shared private state includes pointers to `struct i2s_dma_desc` without defining the type here, so include order and companion implementation must stay consistent. Register masks are plain constants, so misuse in update masks can alter unrelated bits. Any offset drift affects both DAI and PCM behavior.

## Test and Build Signals
Build validation is successful compilation of the BCM63XX aggregate module. Runtime signals are indirect: I2S startup/shutdown writes expected registers, PCM descriptor handling uses matching FIFO/descriptor constants, and platform probe/remove calls link correctly.
