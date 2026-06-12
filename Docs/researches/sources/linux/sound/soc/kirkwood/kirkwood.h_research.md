# Research: sources/linux/sound/soc/kirkwood/kirkwood.h

## Purpose

This header centralizes Kirkwood/MVEBU audio register definitions, PCM limits, shared driver state, and the exported component driver declaration.

## Important APIs and Data Structures

- Register macros cover audio windows, playback/record controls, buffer addresses/sizes/counts, DCO, clock source, error/interrupt status, and I2S format controls.
- PCM sizing macros define maximum buffer, period limits, and period byte ranges.
- `struct kirkwood_dma_data` is the shared private state for the I2S and DMA halves.
- `extern const struct snd_soc_component_driver kirkwood_soc_component` connects `kirkwood-i2s.c` to `kirkwood-dma.c`.

## Control Flow

The header has no direct execution. Its constants drive control-flow decisions in hw_params, trigger, IRQ, DMA prepare, and probe code.

## Dependencies

Consumers rely on Linux integer types, MMIO access semantics in the C files, ASoC substream types, and clock pointers stored in the shared struct.

## Integration Points

Both Kirkwood source files include this header to keep register programming and shared state consistent across CPU DAI and PCM component logic.

## Risks

Register bit mismatches affect stream enable, mute, interrupt, and pointer behavior. Buffer constraints here must match the hardware DMA engine and component PCM limits.

## Test and Build Signals

Successful build of `kirkwood-dma.c` and `kirkwood-i2s.c` verifies the declarations. Runtime signals include coherent playback/record register programming and valid pointer/period behavior.
