# Research: sources/linux/fs/tracefs/Makefile

## Purpose
The tracefs Makefile defines how the tracefs filesystem object is composed and when it is built.

## Important APIs/data structures
It sets `tracefs-objs := inode.o` and appends `event_inode.o`, then builds `tracefs.o` when `CONFIG_TRACING` is enabled through `obj-$(CONFIG_TRACING) += tracefs.o`.

## Control flow
Kbuild compiles `inode.o` and `event_inode.o` into the composite `tracefs.o` object when tracing support is selected. If `CONFIG_TRACING` is disabled, tracefs is omitted.

## Dependencies
The build depends on tracing configuration. The two component files share `internal.h` and collectively implement tracefs mount/inode support plus dynamic eventfs directories.

## Integration points
This file connects tracing configuration to the tracefs implementation. It ensures both the generic tracefs layer and eventfs dynamic event directory layer are linked together.

## Risks
Omitting `event_inode.o` would break eventfs symbols used by `inode.o`; omitting `inode.o` would remove filesystem registration and public creation helpers. The conditional on `CONFIG_TRACING` means consumers must guard tracefs usage when tracing is disabled.

## Test/build signals
Build success with `CONFIG_TRACING=y` should produce `tracefs.o` with symbols from both source files. Runtime signals include tracefs registration and creation of event directories.
