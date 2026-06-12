# Research: sources/linux/samples/watchdog/Makefile

## Purpose
This Kbuild makefile declares the simple watchdog userspace sample.

## Important APIs/data structures
It uses `userprogs-always-y += watchdog-simple`, which asks Kbuild to always build that user program for the directory.

## Control flow
There is no local control flow. Generic Kbuild logic processes `userprogs-always-y`, derives the `watchdog-simple.c` source, and builds a userspace executable.

## Dependencies
It depends on Kbuild user program support and standard userspace C tooling.

## Integration points
It connects `samples/watchdog/watchdog-simple.c` to `scripts/Makefile.userprogs`.

## Risks
The makefile has no custom flags, so any required platform-specific include or link settings would need to be added elsewhere if the sample grows.

## Test/build signals
A samples build should produce a `watchdog-simple` executable.
