# Research: sources/linux/sound/soc/codecs/max98373-sdw.c

## Purpose
This file is the SoundWire bus glue for the MAX98373 smart amplifier. It supplies the SoundWire-specific regmap, power management, port properties, bus callbacks, DAI operations, and driver probe/remove registration while reusing shared MAX98373 component logic from `max98373.c`.

## Important APIs/Data Structures
The main data structure is `struct max98373_priv`, declared in `max98373.h`, with SoundWire fields such as `slave`, `hw_init`, `first_hw_init`, `slot`, and `rx_mask`. The file defines `max98373_reg` defaults, `max98373_sdw_regmap`, `max98373_sdw_dai_ops`, `max98373_sdw_dai`, and the SoundWire driver table. `max98373_sdw_cache_reg` identifies readback registers cached before suspend for fake feedback values while the device is off.

## Control Flow
Probe allocates private state, initializes SoundWire regmap with 32-bit register addresses and 8-bit values, initializes feedback cache, reads slot configuration through `max98373_slot_config()`, and registers `soc_codec_dev_max98373_sdw`. SoundWire attachment calls the update-status path, which eventually runs `max98373_io_init()` after the slave becomes attached. `max98373_io_init()` exits regcache-only mode, performs software reset, sets SoundWire audio mode, configures IV/feedback TX slots and Hi-Z masks, enables speaker path, BDE, and limiter, then marks hardware initialized. DAI hw params set SoundWire stream state and receive masks; bus params configure the SoundWire clock register using `max98373_clock_calculate()`.

## Dependencies
It depends on Linux SoundWire APIs (`sdw_slave`, `sdw_dpn_prop`, stream callbacks), regmap, runtime/system PM, ALSA SoC component registration, and shared MAX98373 symbols exported by `max98373.c`. Register names come from both `max98373.h` and `max98373-sdw.h`.

## Integration Points
The file integrates with the SoundWire core through slave properties, port prep configuration for source port 3 and sink port 1, update-status callbacks, and stream assignment. It integrates with ALSA through the DAI driver named `max98373-sdw-aif1` and the exported shared component driver `soc_codec_dev_max98373_sdw`.

## Risks
Clock calculation silently falls back to 12.288 MHz encoding after logging an error. Slot values are masked to four bits, so invalid firmware data may still select unintended slots. Resume depends on SoundWire initialization completion and may time out after 5 seconds. Register cache bypass/dirty sequencing is important after first hardware init.

## Test/Build Signals
Build coverage requires the kernel SoundWire and ALSA SoC codec configuration that compiles this file. Runtime signals include revision/reset logs from shared reset, SoundWire attach/detach behavior, successful DAI stream setup, and PM resume without `Initialization not complete` errors.
