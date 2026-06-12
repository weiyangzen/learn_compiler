# Research: sources/linux/include/linux/sound.h

## Purpose
This header declares the legacy sound core registration interface used by OSS-style sound devices to register special, mixer, and DSP file operations.

## Important APIs/data structures
The exported functions are `register_sound_special()`, `register_sound_special_device()`, `register_sound_mixer()`, `register_sound_dsp()`, and matching unregister functions for special, mixer, and DSP units. It forward-declares `struct device` and uses `struct file_operations` from included context.

## Control flow
Sound drivers register a set of file operations with a unit or device pointer, receive an integer status or minor allocation result, and later call the matching unregister helper during teardown.

## Dependencies
It includes `uapi/linux/sound.h` for legacy user-visible sound definitions and relies on VFS file operation types being visible to users of the prototypes.

## Integration points
The interface bridges legacy sound drivers with the kernel sound core and device node registration.

## Risks
Registration and unregistration must be balanced by unit. This is a legacy OSS-facing API, so new code may prefer ALSA or newer subsystem interfaces.

## Test/build signals
Build signals include legacy sound drivers resolving these symbols. Runtime signals include device nodes being registered and removed with the expected minor/unit mapping.
