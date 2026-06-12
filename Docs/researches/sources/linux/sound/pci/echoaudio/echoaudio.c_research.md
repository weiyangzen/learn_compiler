# Research: sources/linux/sound/pci/echoaudio/echoaudio.c

## Purpose
This file is the generic ALSA PCI driver body for Echoaudio cards. It is included by per-card wrapper files after feature macros and card-specific DSP code are defined, producing a card-specific module.

## Important APIs and Data Structures
It uses `struct echoaudio`, `struct audiopipe`, and `struct audioformat` from `echoaudio.h`. Major functional areas include firmware caching (`get_firmware()`, `free_firmware_cache()`), PCM open/hw_params/prepare/trigger/pointer paths, ALSA control callbacks for gains, monitor/vmixer, digital mode, S/PDIF mode, clock source, phantom power, VU meters, channels info, IRQ handling, probe, suspend, and resume.

## Control Flow
Probe flows through `snd_echo_probe()` to `__snd_echo_probe()`, creates an ALSA card, calls `snd_echo_create()` for PCI/MMIO/IRQ/comm-page setup and card-specific `init_hw()`, creates PCM devices, optional MIDI, controls, then registers the card. PCM open builds per-stream `audiopipe` state and constraints; hw_params allocates DSP pipes and SG lists; prepare writes audio format; trigger starts/stops/pauses transport for grouped streams; pointer accumulates DMA counter deltas. IRQ handling services hardware, checks all active substreams for elapsed periods, and forwards MIDI bytes when present. Suspend sends the DSP comatose vector and frees IRQ; resume reloads hardware, restores DSP settings, restores selected comm-page fields, and reacquires IRQ.

## Dependencies
It depends on wrapper-defined macros, `snd_echo_ids`, `card_fw`, `pcm_hardware_skel`, card-specific functions such as `init_hw()`, `set_sample_rate()`, `detect_input_clocks()`, and generic DSP helpers included from `echoaudio_dsp.c`. It also depends on ALSA card/PCM/control/rawmidi APIs, Linux PCI, IRQ, firmware, DMA, and MMIO APIs.

## Integration Points
Card wrappers such as `darla20.c`, `darla24.c`, and `echo3g.c` include this file to instantiate modules with different capabilities. `echoaudio.h` provides struct definitions and inline pipe/bus helpers. DSP helper files implement low-level commands used by PCM/control paths.

## Risks
The include-based architecture makes compile-time feature macros part of the ABI for this file. Sample rate is global and protected by `mode_mutex`; mistakes can allow incompatible concurrent streams. IRQ handling must release the spinlock around `snd_pcm_period_elapsed()`. DMA counter accumulation assumes atomic 32-bit reads and handles hardware wrapping manually. Error paths rely heavily on devm/snd managed cleanup plus card private free.

## Test and Build Signals
Build signals vary per card module and feature macro combination. Runtime signals include successful firmware load, PCM registration, mixer/control visibility, stable IRQ-driven period callbacks, correct suspend/resume, and no resource leaks after repeated stream open/close.
