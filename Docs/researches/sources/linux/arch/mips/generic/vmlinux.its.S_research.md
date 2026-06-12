# Research: sources/linux/arch/mips/generic/vmlinux.its.S

## Purpose
Provides a preprocessed FIT image source fragment that embeds a board-specific device tree or image description into the generic MIPS build.

## Important APIs/Data Structures
Important surface area is mostly declarative content in this file rather than named C entry points.

## Control Flow
The assembler preprocessor expands configuration guards and include directives, then `mkimage`/FIT tooling consumes the resulting ITS description during image packaging.
This file participates in selecting or defining FIT configurations rather than runtime control flow in the kernel itself.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.
Its output is consumed by image-generation tooling, not by ordinary kernel C control flow.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
