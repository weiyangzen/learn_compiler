# Research: sources/linux/arch/m68k/include/uapi/asm/Kbuild

## Purpose
Lists the UAPI asm headers that should be exported by kbuild for the m68k userspace ABI surface.

## Important APIs/Data Structures
- The file is mostly guard macros and thin include forwarding, so the exported API surface is its include side effect and selected configuration symbols.

## Control Flow
The file contributes build-time or declaration-time behavior more than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This file integrates with the userspace ABI: libc, tooling, and kernel/userspace interfaces consume these constants or structs directly.

## Risks
Incorrect architecture glue here would have broad downstream effects.

## Test/Build Signals
The primary signal is successful inclusion and use by downstream code.
