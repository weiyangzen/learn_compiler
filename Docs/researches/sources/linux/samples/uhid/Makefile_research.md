# Research: sources/linux/samples/uhid/Makefile

## Purpose
Build the UHID user-space example.

## Important APIs/Data Structures
Declares `userprogs-always-y += uhid-example` and adds exported UAPI headers via `userccflags`.

## Control Flow
Kbuild compiles the UHID example whenever user samples are built.

## Dependencies
Requires exported `<linux/uhid.h>`.

## Integration Points
Connects the UHID C sample to userprog build rules.

## Risks
Runtime requires `/dev/uhid` and privileges; build rules cannot validate that.

## Test/Build Signals
Successful build emits `uhid-example`.
