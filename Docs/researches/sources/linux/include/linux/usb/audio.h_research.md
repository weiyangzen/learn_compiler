# Research: sources/linux/include/linux/usb/audio.h

## Purpose
This header provides shared USB Audio class definitions for kernel code, especially control bookkeeping layered on top of UAPI audio descriptors.

## Important APIs/Data Structures
`struct usb_audio_control` stores a named control, type, data array, and `set`/`get` callbacks. `struct usb_audio_control_selector` groups controls under a selector ID with a descriptor pointer.

## Control Flow
The header defines data containers only. Runtime code builds selector/control lists and invokes per-control callbacks for class requests.

## Dependencies
It includes `uapi/linux/usb/audio.h` for class constants and descriptor definitions, and expects list and descriptor types from including contexts.

## Integration Points
USB audio gadget and class-specific code use these structures to model feature controls and selector descriptors.

## Risks
Callback contracts are not enforced by the type system. The fixed `data[5]` storage may require careful interpretation by each control type.

## Test/Build Signals
Signals include USB audio builds, control enumeration, and set/get callback tests for mixer or feature controls.
