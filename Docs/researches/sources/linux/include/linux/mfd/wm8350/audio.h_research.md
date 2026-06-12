# Research: sources/linux/include/linux/mfd/wm8350/audio.h

## Purpose
This header defines WM8350 audio-codec register addresses, bit masks, clock divider constants, audio interrupt numbers, and codec platform data. It is the shared contract between the WM8350 MFD core and the codec/audio driver.

## Important APIs/Data Structures
There are no callable functions. The macro API covers clock control and FLL programming, DAC/ADC control and digital volumes, LR clock rates, mute behavior, side-tone routing, input/output controls, jack detect, anti-pop, mixer volumes, output volumes, beep, audio-interface formatting, companding, and jack status.

`struct wm8350_audio_platform_data` carries platform-specific anti-pop and VMID timing values, discharge/tie-off options, and codec current levels. `struct wm8350_codec` stores the codec platform device and a pointer to that platform data. Audio IRQ constants cover left/right jack detect, microphone short-circuit detect, and microphone detect.

## Control Flow
This header has no executable flow. The expected codec-driver flow is to use platform data during probe to tune VMID/anti-pop sequencing, program clock and FLL fields before audio streaming, configure ADC/DAC/mixer paths, and handle jack/microphone interrupts through the core IRQ namespace.

## Dependencies
It includes `<linux/platform_device.h>` and uses `u32` bitfields in platform data. It is also included by `wm8350/core.h`, which embeds `struct wm8350_codec` inside the main chip structure.

## Integration Points
The definitions integrate with ALSA SoC codec/DAI setup, platform-device registration, MFD IRQ registration, and WM8350 power-management bits from the core header. `WM8350_HIFI_DAI` identifies the DAI instance exposed by the codec side.

## Risks
Many masks do not include shift macros, so consumers must know whether constants are raw bit masks or already shifted values. Audio paths require coordinated power, clock, and anti-pop sequencing; programming registers independently can create pops, muted paths, or bad sample clocks. Platform timing values are board-sensitive and not validated by this header.

## Test/Build Signals
Build coverage comes from compiling the WM8350 codec code with this header and the core embedding. Runtime signals include codec probe, DAI registration, stable FLL/clock setup, successful playback/capture path enablement, mixer controls working, and jack/microphone IRQs firing as expected.
