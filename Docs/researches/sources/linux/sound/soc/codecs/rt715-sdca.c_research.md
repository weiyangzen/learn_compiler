# Research: sources/linux/sound/soc/codecs/rt715-sdca.c

## Purpose
This file implements the SDCA ASoC component core for the RT715 capture codec. It exposes SDCA mixer controls, DAPM capture routing, SoundWire DAI setup, sample-rate programming, and first-attach hardware initialization for the SDCA flavor of RT715.

## Important APIs/Data Structures
The exported entry points are `rt715_sdca_init()` and `rt715_sdca_io_init()`, used by the SoundWire bus wrapper. `struct rt715_sdca_priv` from the header carries the normal SDCA regmap, MBQ/vendor regmap, SoundWire slave pointer, initialization flags, cached mixer state, and hardware SoundWire version.

Key helpers include `rt715_sdca_index_read/write/update_bits()` for `(nid << 20) | reg` vendor accesses, gain conversion helpers for SDCA volume encoding, ALSA control callbacks for 2-, 4-, and 8-channel gains, SDCA mute controls, and mux callbacks over `RT715_HDA_LEGACY_MUX_CTL1`. The component driver is `soc_codec_dev_rt715_sdca`; DAI instances are `rt715-sdca-aif1` and `rt715-sdca-aif2`.

## Control Flow
`rt715_sdca_init()` allocates driver state, stores both regmaps, puts caches into cache-only mode, registers the component and DAIs, then enables autosuspend. Actual hardware programming is delayed until `rt715_sdca_io_init()` runs on SoundWire attach.

During I/O init, the driver enables regmap I/O, marks runtime PM active on first attach, reads the product revision, selects the external SDCA clock, enables extra DMIC pins depending on revision, triggers DFLL/VAD calibration, enables the SMPU trigger path, unmasks the RT715 SDCA interrupt bit, and marks `hw_init` complete. PCM `hw_params` maps AIF1 to SoundWire port 6 and AIF2 to port 4, adds the slave to the SoundWire stream, writes `RT715_SDW_INPUT_SEL`, and programs the SDCA sample-frequency index on the mic-array clock selector.

## Dependencies
The file depends on ALSA SoC controls, DAPM, PCM parameter helpers, SoundWire stream helpers, regmap, runtime PM, and the RT715 SDCA register/entity definitions in `rt715-sdca.h`. It expects its caller to provide a normal SDCA regmap and an MBQ regmap.

## Integration Points
The SoundWire transport wrapper calls `rt715_sdca_init()` at probe and `rt715_sdca_io_init()` when the slave becomes attached. Machine drivers consume the DAIs `rt715-sdca-aif1` (`DP6 Capture`) and `rt715-sdca-aif2` (`DP4 Capture`). User space sees capture switches/volumes and boost controls for FU0A, FU02, FU06, FU0E, and FU0C, plus DAPM muxes for ADC 22-25.

## Risks
The mux callbacks infer the target mux from the control name using string matching; name changes can break routing. Some controls keep local "original" values to report changes, so stale cached state can affect ALSA change notifications after reset or resume. AIF rate capabilities advertise only 44.1/48 kHz even though `hw_params` accepts a wider SDCA rate table. Vendor MBQ writes are not retried, and initialization behavior differs by product revision.

## Test/Build Signals
Build requires ASoC, SoundWire, regmap, and runtime PM support. Runtime checks should verify SoundWire attach initializes the codec once, both capture DAIs add/remove ports correctly, the SDCA frequency index changes with `hw_params`, ADC mux selections survive DAPM updates, and mixer/boost get-put round trips work across suspend/resume.
