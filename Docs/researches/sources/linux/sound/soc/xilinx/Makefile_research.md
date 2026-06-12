# Research: sources/linux/sound/soc/xilinx/Makefile

## Purpose

`Makefile` connects the Xilinx ASoC Kconfig symbols to their source objects. It builds separate modules/objects for I2S, audio formatter PCM, and S/PDIF support.

## Important APIs/Data Structures

- `snd-soc-xlnx-i2s-y := xlnx_i2s.o`
- `snd-soc-xlnx-formatter-pcm-y := xlnx_formatter_pcm.o`
- `snd-soc-xlnx-spdif-y := xlnx_spdif.o`
- `obj-$(CONFIG_SND_SOC_XILINX_...)` selects each composite object.

## Control Flow

There is no runtime control flow. Kbuild includes each object according to the enabled Kconfig symbol.

## Dependencies

The file depends on Kbuild and the local Kconfig symbols. Runtime dependencies such as clocks, MMIO resources, IRQs, and device-tree properties are handled by the individual drivers.

## Integration Points

This Makefile keeps DAI IP drivers (`xlnx_i2s.o`, `xlnx_spdif.o`) separate from the PCM formatter component (`xlnx_formatter_pcm.o`), allowing platforms to compose them through ASoC card bindings.

## Risks

Independent build selection can produce partial support; for example, the I2S DAI can build without the formatter PCM component. There are no composite links between the files, so cross-driver integration depends on runtime ASoC card configuration.

## Test/Build Signals

Expected build artifacts are `snd-soc-xlnx-i2s`, `snd-soc-xlnx-formatter-pcm`, and `snd-soc-xlnx-spdif` when their symbols are enabled.
