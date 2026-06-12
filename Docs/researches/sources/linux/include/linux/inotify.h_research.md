# Research: sources/linux/include/linux/inotify.h

## Purpose
Bridges kernel inotify code to the UAPI constants and fsnotify mark infrastructure.

## Important APIs/Data Structures
Includes `uapi/linux/inotify.h` and `linux/fsnotify_backend.h`; the listed header primarily centralizes in-kernel inclusion for inotify users.

Representative macros/constants: `ALL_INOTIFY_BITS`.

## Control Flow
Inotify implementation and users include this header to access event masks and fsnotify backend types.

## Dependencies
- Direct includes: `uapi/linux/inotify.h`.

## Integration Points
Connects the inotify ABI to fsnotify internals.

## Risks
Most behavior lives in implementation files and UAPI headers. Changes here mainly affect include dependencies and build visibility.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
