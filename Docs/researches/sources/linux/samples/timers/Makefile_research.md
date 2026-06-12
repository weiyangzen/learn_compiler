# Research: sources/linux/samples/timers/Makefile

## Purpose
Build the HPET user-space example.

## Important APIs/Data Structures
Declares `userprogs-always-y += hpet_example` and adds `usr/include` to user C flags.

## Control Flow
Kbuild compiles `hpet_example.c` when user samples are built.

## Dependencies
Depends on exported Linux UAPI headers.

## Integration Points
Connects the HPET timer example to the samples userprog build.

## Risks
Build availability does not imply `/dev/hpet` exists at runtime.

## Test/Build Signals
Successful build emits `hpet_example`.
