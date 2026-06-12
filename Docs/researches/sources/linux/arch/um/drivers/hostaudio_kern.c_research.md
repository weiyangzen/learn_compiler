# Research: sources/linux/arch/um/drivers/hostaudio_kern.c

## Purpose
UML sound relay driver that proxies OSS-style `/dev/dsp` and `/dev/mixer` operations to host device nodes.

## Important APIs/data structures
Important structures are `hostaudio_state` and `hostmixer_state`. Main entry points are `hostaudio_read`, `hostaudio_write`, `hostaudio_ioctl`, `hostaudio_open`, `hostmixer_ioctl_mixdev`, `hostmixer_open_mixdev`, and the module init/exit functions.

## Control flow
Module init registers one DSP and one mixer device. Open paths translate guest file modes into host open flags for the configured host paths, read/write copy data through kernel buffers, and ioctl forwards selected OSS commands with user-space argument marshalling where needed.

## Dependencies
Depends on host file wrappers in `os.h`, sound core registration APIs, and optional command-line/module parameters `dsp` and `mixer`.

## Integration points
This file stands alone in the subset but is enabled by `CONFIG_UML_SOUND` from `drivers/Kconfig` and linked by `drivers/Makefile`.

## Risks
It assumes legacy OSS-compatible host devices and copies full user buffers into kernel memory for each call. Large I/O sizes or missing host device paths are the main operational risks.

## Test/build signals
Signals are successful module registration, clear boot log of the chosen host device paths, and working guest audio or mixer ioctls when the host OSS devices exist.
