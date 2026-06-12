# Research: sources/linux/sound/pci/oxygen/oxygen.c

## Purpose
This is the generic C-Media CMI8788/CMI8787 PCI card driver and model table for reference Oxygen boards plus several compatible cards, including Xonar DG/DGX delegation. It maps PCI subsystem IDs to `struct oxygen_model` configurations and implements AK4396/WM8785/AK5385 board support.

## Important APIs/Data Structures
Key data includes the `oxygen_ids` PCI table, `enum` model IDs, `struct generic_data` with AK4396 and WM8785 shadow registers, and the base `model_generic`. Important local helpers are `ak4396_write()`, `wm8785_write()`, model-specific init/resume/cleanup callbacks, PCM parameter callbacks, mixer callbacks, and register dump callbacks.

## Control Flow
Module probe enters `generic_oxygen_probe()`, checks the per-card `enable` array, then calls `oxygen_pci_probe()` with `get_oxygen_model()`. `get_oxygen_model()` starts from `model_generic`, switches on `driver_data`, and mutates callbacks, names, channel counts, clock selections, and `device_config`. Runtime control flows through model callbacks invoked by the common library, mixer, and PCM code.

## Dependencies
This file depends on the common Oxygen core (`oxygen.h`, `oxygen_io.c`, `oxygen_lib.c`, `oxygen_mixer.c`, `oxygen_pcm.c`), codec headers `ak4396.h` and `wm8785.h`, ALSA control/PCM APIs, and Xonar DG model data from `xonar_dg.h`.

## Integration Points
It registers a `pci_driver`, exports card identity through ALSA, and integrates with the common probe path by supplying a model resolver. Codec updates are integrated with ALSA mixer controls through the `oxygen_model` callbacks for volume, mute, filters, and ADC/DAC parameter changes.

## Risks
The source snapshot contains duplicated tokens around `meridian_dig_source_info()`, which is a likely compile-time syntax risk. Model mutation is dense; a missed field can expose nonexistent PCMs or wrong clocking. GPIO polarity mistakes affect headphone amps and SPDIF input selection.

## Test/Build Signals
Build signals include successful compilation of `snd-oxygen.o` and no syntax errors in the model code. Runtime signals include correct PCI ID matching, ALSA card registration, working AK4396/WM8785 register dumps, and playback/capture controls matching the detected board.
