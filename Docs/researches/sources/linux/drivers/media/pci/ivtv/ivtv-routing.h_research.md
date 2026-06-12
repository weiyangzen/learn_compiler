# Research: sources/linux/drivers/media/pci/ivtv/ivtv-routing.h

## Purpose
Declares the ivtv audio/video routing helpers that apply current logical input settings to card hardware.

## Important APIs/Data Structures
The header exposes `ivtv_audio_set_io(struct ivtv *itv)` and `ivtv_video_set_io(struct ivtv *itv)`.

## Control Flow
No executable flow exists here. Callers include the header to invoke the routing operations implemented in `ivtv-routing.c`.

## Dependencies
Requires `struct ivtv` to be declared before use, normally through `ivtv-driver.h`.

## Integration Points
Used by ioctl/input handling paths and any code that changes selected input or radio state and then needs hardware routing reapplied.

## Risks
The API takes only the device pointer, so it assumes `itv->active_input`, `itv->audio_input`, radio flags, and card descriptors are already valid.

## Test/Build Signals
Build checks are limited to prototype matching. Runtime validation belongs to callers that switch input and verify the selected audio/video source.
