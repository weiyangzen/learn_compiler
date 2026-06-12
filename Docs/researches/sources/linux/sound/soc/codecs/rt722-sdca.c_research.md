# Research: sources/linux/sound/soc/codecs/rt722-sdca.c

## Purpose
This file implements the RT722 SDCA ASoC codec core. It provides headphone and speaker playback, headset and DMIC capture, SDCA controls, DAPM routes/events, combo-jack and HID button detection, hardware-version-aware presets, SoundWire DAI operations, and exported vendor index access helpers.

## Important APIs/Data Structures
Exported APIs are `rt722_sdca_init()`, `rt722_sdca_io_init()`, `rt722_sdca_index_write()`, `rt722_sdca_index_read()`, and `rt722_sdca_jack_detect()`. `RT722_NID_ADDR()` packs vendor NID/register addresses into the combined regmap address space.

Important callbacks include button/HID parsing, headset mode detection, delayed jack/button work handlers, jack registration, gain get/put, FU0F/FU1E capture mute synchronization, DMIC gain controls, ADC mux controls, DAPM events for FU/PDE blocks, SoundWire stream setup/free, and hardware preset functions for DMIC, amp, and jack blocks. The component driver is `soc_sdca_dev_rt722`.

## Control Flow
`rt722_sdca_init()` allocates state, stores the combined regmap and SoundWire slave, enables cache-only mode, initializes mutexes and delayed work, initializes software mute mirrors, and registers the component with three DAIs. `rt722_sdca_io_init()` enables I/O, sets up runtime PM on first attach, reads product version into `hw_vid`, runs DMIC/amp/jack preset routines, marks cache dirty on reinit, and sets `hw_init`.

PCM `hw_params` maps AIF1 playback/capture to ports 1/2, AIF2 playback to port 3, and AIF3 DMIC capture to port 6. It adds the slave to the SoundWire stream, validates channel count, maps 44.1/48/96/192 kHz to SDCA rate indexes, and writes the active function's sample-frequency control. Jack work reads SDCA detected mode and HID buffer packets, reports ALSA jack/button state, and polls for button release.

## Dependencies
The file depends on ASoC controls/DAPM, ALSA jack reporting, PCM helpers, SoundWire stream helpers and registers, regmap, runtime PM, delays, bit operations, and definitions in `rt722-sdca.h`.

## Integration Points
`rt722-sdca-sdw.c` creates the regmap, calls the init hooks, and schedules jack/button work from SDCA interrupts. Machine drivers use DAIs `rt722-sdca-aif1`, `rt722-sdca-aif2`, and `rt722-sdca-aif3`, and connect jack reporting through the component jack-detect callback. The exported index helpers are declared in the header for use by other listed RT722 code.

## Risks
Hardware preset sequences depend on function-status bits and `hw_vid`; incorrect revision detection can skip or apply the wrong register sequence. Jack calibration loops can time out and only log debug messages. HID button parsing is hand-coded from packet bytes and can miss unsupported encodings. Software mute mirrors for FU0F/FU1E must stay consistent with DAPM and mixer callbacks. `hw_params` advertises the same stereo rate mask as the DAI, but rejects rates outside the four implemented cases.

## Test/Build Signals
Build requires ASoC, SoundWire, regmap, runtime PM, and jack support. Runtime tests should cover all three DAIs, 44.1/48/96/192 kHz sample-rate programming, rejected unsupported rates, DAPM power transitions, mixer/DMIC gain controls, ADC muxes, jack insertion/removal, button press/release, VA/VB initialization differences, attach reinit, and suspend/resume.
