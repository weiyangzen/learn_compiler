# Research: sources/linux/lib/raid/Makefile

## Purpose
`raid/Makefile` delegates RAID library building to the XOR subdirectory.

## Important APIs/Data Structures
- `obj-y += xor/` unconditionally descends into `sources/linux/lib/raid/xor`.

## Control Flow
Kbuild always visits the XOR subdirectory, where configuration-specific object selection happens.

## Dependencies
This Makefile depends on the `xor/Makefile` to decide actual object files based on Kconfig symbols.

## Integration Points
It connects the parent RAID library directory to the XOR implementation and tests.

## Risks
Because descent is unconditional, any syntax or configuration issue in the XOR subdirectory can affect builds even when the final XOR objects are disabled.

## Test/Build Signals
Build signals include Kbuild entering `lib/raid/xor` and then honoring `CONFIG_XOR_BLOCKS`, architecture options, and test configuration there.

