# Research: sources/linux/include/linux/platform_data/asoc-imx-ssi.h

## Purpose
Defines platform data and FIQ symbols for i.MX SSI audio controller integration, including AC97 and I2S mode flags.

## Important APIs/Data Structures
Extern symbols describe the SSI FIQ code and buffer locations. `struct imx_ssi_platform_data` contains mode flags such as `IMX_SSI_DMA`, `IMX_SSI_USE_AC97`, `IMX_SSI_NET`, `IMX_SSI_SYN`, and `IMX_SSI_USE_I2S_SLAVE`, plus AC97 reset callbacks.

## Control Flow
Machine setup provides flags and reset hooks. The SSI driver uses them to select DMA/FIQ and protocol behavior and may call AC97 reset hooks during codec initialization.

## Dependencies
Forward-declares `struct snd_ac97`; uses basic integer types.

## Integration Points
Connects i.MX ASoC SSI controller code, AC97 codec reset handling, FIQ support, and IRQ-to-FIQ configuration through `mxc_set_irq_fiq()`.

## Risks
Mode flags can conflict with board wiring or codec protocol. FIQ symbol linkage is architecture/platform specific and must match the FIQ implementation.

## Test/Build Signals
Build i.MX ASoC SSI with AC97/I2S variants. Runtime checks should cover playback/capture, AC97 reset sequencing, and FIQ/DMA interrupt behavior.
