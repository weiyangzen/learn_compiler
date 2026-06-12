# Research: sources/linux/arch/x86/platform/Makefile

## Purpose
This Makefile is the top-level aggregator for x86 platform-specific subdirectories under `arch/x86/platform/`.

## Important APIs/data structures
- `obj-y += .../`: kbuild linkage entries for `atom`, `ce4100`, `efi`, `geode`, `iris`, `intel`, `intel-mid`, `intel-quark`, `olpc`, `scx200`, `ts5500`, and `uv`.

## Control flow
There is no runtime control flow. Build control flow is purely declarative: kbuild descends into each listed subdirectory and compiles whatever that directory exposes.

## Dependencies
It depends on the Linux kbuild system and on each referenced subdirectory having a valid nested Makefile.

## Integration points
This file is the build-time integration point that makes the x86 platform tree part of the kernel image.

## Risks
Any mistaken `obj-y` entry silently changes platform coverage for all x86 builds. Reordering is usually harmless, but removal or typo breaks entire platform slices.

## Test/build signals
The only direct signals are successful kbuild recursion into the listed subdirectories and the presence of their objects in build artifacts.
