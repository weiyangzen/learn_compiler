# Research: sources/linux/arch/parisc/boot/compressed/firmware.c

## Purpose
Thin wrapper that reuses the generic PARISC firmware support implementation inside the compressed boot environment.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
There is no local control flow; preprocessing textually includes `../../kernel/firmware.c`, so behavior is entirely delegated to that implementation under the bootloader compile flags.

## Dependencies
Direct include dependencies: `../../kernel/firmware.c`. The file also depends on shared kernel-side source inclusion.

## Integration Points
Provides firmware helper code to the compressed boot image without maintaining a second copy.

## Risks
This inclusion model is tightly coupled to the kernel-side source file. Changes in the included file can introduce dependencies or assumptions that no longer hold in the stripped bootloader environment.

## Test/Build Signals
Signal is indirect: the compressed boot image must still compile and link after changes to `arch/parisc/kernel/firmware.c`.
