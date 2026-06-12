# Research: sources/linux/sound/usb/caiaq/device.h

## Purpose
Defines product IDs, command constants, device specification layout, and the shared CAIAQ device context.

## Important APIs/data structures
Defines `USB_VID_NATIVEINSTRUMENTS`, multiple `USB_PID_*` constants, EP buffer sizes, EP1 command IDs, `struct caiaq_device_spec`, `struct snd_usb_caiaqdev`, callback info, helper macros, and command/audio parameter prototypes.

## Control flow
No executable flow. It lays out all shared state used by device, audio, MIDI, control, and input files.

## Dependencies
Includes generic USB audio state from `../usbaudio.h` and conditionally includes input-related fields when `CONFIG_SND_USB_CAIAQ_INPUT` is enabled.

## Integration points
Every CAIAQ implementation file includes this header. EP1 command constants coordinate command construction and reply dispatch across files.

## Risks
`struct caiaq_device_spec` is packed firmware ABI; field order and sizes must not change. `MAX_STREAMS` bounds arrays used by audio. Optional input fields must match Makefile/Kconfig object selection.

## Test/build signals
Build signal is successful compilation with and without input support. Runtime signal is correct parsing of the device spec into stream/MIDI/control setup.
