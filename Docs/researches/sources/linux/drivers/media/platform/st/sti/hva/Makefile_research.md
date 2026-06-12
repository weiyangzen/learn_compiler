# Research: sources/linux/drivers/media/platform/st/sti/hva/Makefile

## Purpose
This Makefile defines the object composition for the ST HVA encoder module.

## Important APIs/data structures
The main target is `st-hva.o`, controlled by `CONFIG_VIDEO_STI_HVA`. Core objects are `hva-v4l2.o`, `hva-hw.o`, `hva-mem.o`, and `hva-h264.o`. `hva-debugfs.o` is added when `CONFIG_VIDEO_STI_HVA_DEBUGFS` is enabled.

## Control flow
There is no runtime flow. Kbuild links the selected objects into the HVA module according to Kconfig.

## Dependencies
The Makefile depends on HVA Kconfig symbols. The core object list assumes H.264 encoder support is always part of the module.

## Integration points
This file ties the V4L2 frontend, hardware layer, memory helpers, H.264 codec backend, and optional debugfs diagnostics into one module.

## Risks
Object selection must stay aligned with references in the V4L2 frontend. If new encoder backends or optional features are added, missing Makefile entries will cause unresolved symbols or unavailable formats.

## Test/build signals
Build output should produce `st-hva` containing core objects, and include `hva-debugfs.o` only when debugfs support is configured.
