# Research: sources/linux/fs/zonefs/Makefile

## Purpose
This Makefile describes how the zonefs filesystem is compiled.

## Important APIs and Data Structures
- `ccflags-y += -I$(src)` adds the source directory to include search paths, which supports local trace header inclusion.
- `obj-$(CONFIG_ZONEFS_FS) += zonefs.o` ties object building to the Kconfig option.
- `zonefs-y := super.o file.o sysfs.o` lists the objects linked into the zonefs composite object.

## Control Flow
There is no runtime control flow. During the kernel build, Kbuild compiles `super.c`, `file.c`, and `sysfs.c`, links them into `zonefs.o`, and includes it according to the configured tristate.

## Dependencies
The Makefile depends on Kbuild composite object rules and the `CONFIG_ZONEFS_FS` symbol. The local include flag supports `trace.h` and generated trace include expectations.

## Integration Points
`Kconfig` controls the symbol used here. `super.c` creates tracepoints, while `file.c` includes the local trace header; the include path keeps that layout buildable.

## Risks
Adding new zonefs implementation files requires updating `zonefs-y`; otherwise code may compile nowhere. Removing `-I$(src)` can break local trace include resolution.

## Test and Build Signals
Successful built-in and module builds verify the object list. Tracepoint generation also validates the include path and local `trace.h` setup.
