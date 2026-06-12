# Research: sources/linux/sound/soc/xilinx/xlnx_i2s.c

## Purpose

`xlnx_i2s.c` implements the ASoC DAI driver for Xilinx I2S transmitter and receiver soft IP. It registers either playback or capture DAI instances based on device-tree compatible strings, configures serial-clock divisors, programs channel registers, and toggles core enable on stream triggers.

## Important APIs/Data Structures

- `struct xlnx_i2s_drv_data` stores the dynamic DAI driver, MMIO base, sysclk, data width, channel count, LRCLK mode, and rate constraint structures.
- DAI ops include `.trigger`, `.set_sysclk`, `.set_clkdiv`, `.startup`, and `.hw_params`.
- Device-tree properties `xlnx,num-channels` and `xlnx,dwidth` determine DAI channel count and format.
- `I2S_I2STIM_OFFSET` stores the SCLK divider, and `I2S_CH0_OFFSET` plus channel offsets configure channel IDs.

## Control Flow

Probe allocates state, maps MMIO, reads channel count and data width, validates data width as 16 or 24 bits, selects transmitter versus receiver behavior by compatible string, reads whether the core uses 32-bit LRCLK, and registers one DAI.

`set_sysclk()` records the parent clock and installs a rational rate constraint based on sysclk, bits per sample, channel count, and a divider denominator range of 1-255. Startup applies that rate constraint when sysclk is known. `hw_params()` computes and writes the SCLK divider if sysclk was set, then writes channel register values for each stereo pair. Trigger writes core enable on start/resume/pause-release and clears it on stop/suspend/pause-push.

## Dependencies

The driver depends on platform MMIO resources, OF properties/compatibles, ALSA SoC DAI APIs, PCM params, and rate-constraint helpers.

## Integration Points

Compatible strings are `xlnx,i2s-transmitter-1.0` and `xlnx,i2s-receiver-1.0`. The driver is usually paired with an audio formatter PCM component and an ASoC card binding. Clock setup may come from another component or machine driver via `snd_soc_dai_set_sysclk()` or `snd_soc_dai_set_clkdiv()`.

## Risks

`set_clkdiv()` clears `sysclk`, bypassing later automatic rate constraints. Sysclk-derived dividers must fit 8 bits and divide evenly; otherwise hw_params fails. The driver doubles `xlnx,num-channels`, so the property is interpreted as stereo-pair count. Trigger writes only `I2S_CORE_CTRL_ENABLE`, which can clear other control bits unless the hardware treats those as read-only or reset-state safe.

## Test/Build Signals

Runtime validation includes successful probe with valid OF properties, DAI registration as `xlnx_i2s_playback` or `xlnx_i2s_capture`, accepted 16/24-bit formats, valid SCLK divider programming for requested rates, and core enable toggling on ALSA trigger commands.
