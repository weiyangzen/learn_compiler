# Research: sources/linux/sound/usb/6fire/chip.h

## Purpose
Declares the central 6Fire driver context shared by all 6fire implementation files.

## Important APIs/data structures
Defines `struct sfire_chip` with USB device, ALSA card, interface count, module-parameter index, shutdown flag, and pointers to `midi_runtime`, `pcm_runtime`, `control_runtime`, and `comm_runtime`.

## Control flow
No executable control flow. The structure is allocated as ALSA card private data in `chip.c`, populated during probe, and consulted by submodules for shared device state.

## Dependencies
Includes `common.h`, which supplies forward declarations and common Linux/ALSA/USB includes.

## Integration points
Every 6fire subsystem stores its runtime pointer in this structure after successful init and clears it on destroy. The `shutdown` flag is used by communication and PCM paths to stop resubmission after disconnect.

## Risks
The struct is embedded in `struct snd_card`; code must not access it after card teardown may have freed the private data. Null subsystem pointers are meaningful during partial probe failure and abort paths.

## Test/build signals
Build signal is successful sharing across all 6fire objects. Runtime signal is orderly init/destroy with each runtime pointer populated only after initialization succeeds.
