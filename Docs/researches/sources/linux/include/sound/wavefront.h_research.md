# Research: sources/linux/include/sound/wavefront.h

## Purpose
Declares Turtle Beach WaveFront synthesizer constants, patch/sample/program structures, hardware access state, and control APIs used by the WaveFront driver.

## Important APIs/Data Structures
- Structures: `wf_envelope`, `wf_lfo`, `wf_patch`, `wf_layer`, `wf_program`, `wf_sample_offset`, `wf_drum`.
- Key macros/constants include `__SOUND_WAVEFRONT_H__`, `NUM_MIDIKEYS`, `NUM_MIDICHANNELS`, `WFC_DEBUG_DRIVER`, `WFC_FX_IOCTL`, `WFC_PATCH_STATUS`, `WFC_PROGRAM_STATUS`, `WFC_SAMPLE_STATUS`, `WFC_DISABLE_INTERRUPTS`, `WFC_ENABLE_INTERRUPTS`, `WFC_INTERRUPT_STATUS`, `WFC_ROMSAMPLES_RDONLY`, `WFC_IDENTIFY_SLOT_TYPE`, `WFC_DOWNLOAD_SAMPLE`, and 188 more.

## Control Flow
The header declares the state containers and public call sequence; driver code allocates the core structure, initializes hardware resources, registers ALSA devices, services interrupts or callbacks, then tears state down through the paired close/free helpers.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
Integrates legacy ALSA core facilities with card-specific drivers, exposing state objects and callback/prototype contracts used by PCM, mixer, MIDI, timer, and hardware interrupt code.

## Risks
The header is shared by multiple drivers, so changes to structs, constants, or prototypes can create build breaks or ABI mismatches in consumers. The large macro surface increases the chance of name collisions or stale constants when synchronized with hardware documentation.

## Test/Build Signals
Build coverage comes from compiling the matching ALSA driver and any in-tree consumers. Runtime signals are successful probe/open/close flows and hardware behavior matching the declared constants and callbacks.
