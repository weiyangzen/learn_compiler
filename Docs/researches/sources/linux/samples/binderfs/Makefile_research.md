# Research: sources/linux/samples/binderfs/Makefile

## Purpose
Builds the Android binderfs userspace sample program.

## Important APIs/Data Structures
Uses `userprogs-always-y += binderfs_example` and adds `userccflags += -I usr/include` so installed/generated UAPI headers are found.

## Control Flow
Kbuild compiles the sample whenever the binderfs sample directory is selected.

## Dependencies
Depends on `binderfs_example.c`, kernel UAPI headers, and parent selection by `CONFIG_SAMPLE_ANDROID_BINDERFS`.

## Integration Points
Connects the Kconfig binderfs sample option to the user program build.

## Risks
Header path availability is essential; missing installed headers will fail compilation.

## Test/Build Signals
With the sample config enabled and headers installed, the build should produce `binderfs_example`.
