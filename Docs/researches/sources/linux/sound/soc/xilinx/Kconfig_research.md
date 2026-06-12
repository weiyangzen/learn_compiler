# Research: sources/linux/sound/soc/xilinx/Kconfig

## Purpose

`Kconfig` defines ALSA SoC configuration options for Xilinx soft-IP audio blocks: I2S, audio formatter PCM, and S/PDIF. It presents them under a local `Xilinx` menu.

## Important APIs/Data Structures

- `SND_SOC_XILINX_I2S` enables Xilinx I2S playback/capture DAI support.
- `SND_SOC_XILINX_AUDIO_FORMATTER` enables the Xilinx audio formatter PCM platform component.
- `SND_SOC_XILINX_SPDIF` enables Xilinx S/PDIF playback/capture DAI support.

## Control Flow

There is no runtime control flow. Selecting each tristate controls the matching object in the Xilinx Makefile. The options are independent; a usable sound card typically combines a DAI driver with the formatter PCM component and machine/simple-card wiring elsewhere.

## Dependencies

The options rely on the parent ASoC menu context and the broader ALSA SoC framework. No explicit device-tree, clock, or DMA dependencies are encoded here, though the drivers require platform resources at runtime.

## Integration Points

This file feeds `sound/soc/xilinx/Makefile`. The help text documents how I2S and S/PDIF IP blocks relate to AES/PCM conversion, while the formatter option provides the platform PCM side.

## Risks

Because no explicit dependencies are declared, users can build individual pieces that do not form a complete runtime audio path. Device-tree correctness and machine-card wiring are left to platform integration outside this Kconfig file.

## Test/Build Signals

Build validation is enabling each option as built-in or module and observing the corresponding `snd-soc-xlnx-*` object. Runtime validation requires matching device-tree compatibles and resources for the selected IP block.
