# Research: sources/linux/sound/soc/codecs/rt1017-sdca-sdw.c

## Purpose

`rt1017-sdca-sdw.c` is the SoundWire SDCA ASoC driver for the Realtek RT1017 amplifier. It handles SoundWire probe, SDCA register access, component controls, DAPM routing, PCM hardware parameter programming, port/stream attachment, jack status initialization, and runtime power management hooks.

## Important APIs and Data Structures

The file uses `struct rt1017_sdca_priv` from `rt1017-sdca-sdw.h`, which stores the SoundWire slave, regmap, component, initialization and hardware-initialization flags, first-hw-init flag, and two TX/RX `sdw_stream_runtime` pointers. `rt1017_sdca_regmap` describes a 32-bit SDCA register address and 8-bit value regmap over SoundWire MBQ-style addressing.

Controls include DAC playback switch/volume and speaker boost/feedback related controls. DAPM widgets model AIF inputs/outputs, DAC, speaker output, and feedback/capture paths. DAIs expose amplifier playback and feedback capture through SoundWire stream names, and `rt1017_sdca_ops` wires startup, shutdown, hw_params, hw_free, set_stream, and mute callbacks.

## Control Flow

SoundWire probe allocates private state, attaches it to the slave, initializes regmap, records the slave pointer, and registers the ASoC component/DAIs. The driver uses SoundWire callbacks to perform hardware initialization when the device becomes available, marks initialization state, and registers component controls and DAPM routes.

`rt1017_sdca_pcm_hw_params()` maps PCM rates to SDCA frequency indexes, configures SoundWire port parameters and transport parameters, writes SDCA sample-frequency controls, and prepares the stream for playback or capture. Shutdown/hw_free detach and clear stream state. DAPM and control callbacks update SDCA function-unit gain/mute and power controls through regmap writes.

## Dependencies

The file depends on the SoundWire bus and codec helper APIs, regmap over SoundWire, ASoC component/DAI/DAPM/control APIs, PM runtime, and local `rt1017-sdca-sdw.h`. It integrates with SDCA entity/control IDs rather than traditional I2C register addresses.

## Integration Points

Machine drivers bind to the RT1017 SoundWire DAIs and pass SoundWire stream runtimes through `set_stream`. The SoundWire bus supplies enumeration, attachment, port configuration, and transport setup. DAPM routes connect playback to the speaker path and capture to feedback/sense outputs. Runtime PM and SoundWire status callbacks coordinate hardware initialization and cache synchronization.

## Risks

SoundWire initialization is stateful and depends on bus attach/status ordering; stream operations before hardware initialization can fail. Rate support depends on the driver's PCM-rate-to-SDCA-index mapping and port configuration. Regmap writes over SoundWire can fail asynchronously with bus errors, so unhandled errors in control paths can hide hardware state mismatches. The driver manages both playback and capture stream pointers, so cleanup ordering matters.

## Test and Build Signals

Build coverage requires SoundWire, SDCA codec support, regmap, PM runtime, and ASoC. Runtime signals include successful SoundWire enumeration, hardware init, component registration, valid `hw_params` for advertised playback/capture rates, successful port prepare/enable, mute and volume control writes, DAPM speaker output, feedback capture, suspend/resume behavior, and clean stream detach on shutdown/hw_free.
