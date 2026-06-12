# Research: sources/linux/arch/parisc/boot/compressed/real2.S

## Purpose
Compressed-boot wrapper for the shared low-level real-mode assembly support.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
No local flow exists; the file textually includes `../../kernel/real2.S` so the compressed boot image reuses the same low-level assembly path.

## Dependencies
Direct include dependencies: `../../kernel/real2.S`. The file also depends on shared kernel-side source inclusion.

## Integration Points
Keeps the bootloader aligned with the kernel copy of the real-mode helper sequence.

## Risks
As with `firmware.c`, the wrapper inherits any future dependency drift from the shared source and can fail if kernel-side assumptions outgrow the bootloader environment.

## Test/Build Signals
The signal is successful assembly/link of the compressed image and early boot progression through the real-mode helper path.
