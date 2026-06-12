# Research: sources/linux/sound/usb/caiaq/audio.h

## Purpose
Declares the CAIAQ audio subsystem lifecycle API.

## Important APIs/data structures
Provides prototypes for `snd_usb_caiaq_audio_init`, `snd_usb_caiaq_audio_disconnect`, and `snd_usb_caiaq_audio_free`.

## Control flow
No implementation flow. The functions are invoked by device setup, disconnect, and card private free paths.

## Dependencies
Relies on `struct snd_usb_caiaqdev` being declared before use through `device.h` include ordering in implementation files.

## Integration points
`device.c` calls these functions when the device specification reports audio channels and during teardown.

## Risks
Header does not include `device.h` itself, so include order matters. Disconnect and free are separate phases and must both be called in the correct lifetime.

## Test/build signals
Build signal is successful inclusion from `device.c`. Runtime signal is audio resources initialized only for devices with audio endpoints and released on disconnect/free.
