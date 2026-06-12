# Research: sources/linux/sound/pci/echoaudio/echo3g_dsp.c

## Purpose
This file provides Echo3G-specific hardware initialization and default mixer/phantom-power setup around shared 3G helper functions.

## Important APIs and Data Structures
It forward-declares 3G helper functions implemented in `echoaudio_3g.c`. Important functions are `init_hw()`, `set_mixer_defaults()`, and `set_phantom_power()`. It configures `struct echoaudio` fields for MIDI, firmware selection, external box type, clock capabilities, card name, pipe/bus layout, digital modes, phantom power, and nominal-level availability.

## Control Flow
`init_hw()` enables local IRQs, validates the Echo3G subsystem ID, initializes the comm page, seeds the frequency register, sets DSP firmware, loads firmware and ASIC, interprets the returned external box type, and sets Gina3G or Layla3G layouts. `set_mixer_defaults()` sets default S/PDIF RCA mode, consumer audio state, phantom power off, clears bad-board status, and initializes line levels. `set_phantom_power()` toggles `E3G_PHANTOM_POWER` in the control register and writes it to the DSP.

## Dependencies
It depends on `echoaudio.h`, wrapper-provided firmware indexes, 3G constants, and helper functions from `echoaudio_3g.c` and shared DSP code.

## Integration Points
It is included by `echo3g.c` before the generic driver. `echoaudio.c` uses these functions indirectly during probe, control creation, and phantom power control callbacks.

## Risks
Probe depends on load firmware returning a valid Gina3G or Layla3G box type. `local_irq_enable()` during init is unusual and may matter for context assumptions. Incorrect box detection changes every dynamic pipe and bus index.

## Test and Build Signals
Build signal is successful Echo3G module compilation. Runtime signals include correct card name selection, MIDI/phantom controls appearing only when supported, and successful control-register writes when phantom power changes.
