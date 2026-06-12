# Research: sources/linux/drivers/media/pci/cx18/cx18-ioctl.h

## Purpose
This header exposes ioctl helper functions shared by driver initialization, controls, fileops, and VBI processing.

## Important APIs/Data Structures
It declares VBI service helpers `cx18_service2vbi()`, `cx18_expand_service_set()`, and `cx18_get_service_set()`, video-device setup helper `cx18_set_funcs()`, and internal setters `cx18_do_s_std()`, `cx18_do_s_frequency()`, and `cx18_do_s_input()`.

## Control Flow
The header has no executable logic. Driver first-open uses the setters to force initial input, standard, and frequency. Controls use VBI helpers to initialize service lines. Stream registration uses `cx18_set_funcs()` to install ioctl operations.

## Dependencies
It relies on V4L2 sliced VBI, frequency, standard, and video-device types plus a forward-declared `struct cx18`.

## Integration Points
`cx18-driver.c`, `cx18-controls.c`, and `cx18-fileops.c` call these helpers to keep ioctl-side behavior centralized rather than duplicating input/standard/frequency logic.

## Risks
The setters perform hardware state changes and locking must be handled by callers where required. Prototype changes affect multiple driver paths.

## Test/Build Signals
Build/link success confirms helper definitions match declarations. Runtime evidence includes initial tuning and VBI default setup working through first-open and control paths.
