# Research: sources/linux/arch/powerpc/platforms/82xx/pq2.c

## Purpose
This file provides common PowerQUICC II restart support.

## Important APIs/Data Structures
The only public API is `pq2_restart(char *cmd)`, marked `__noreturn` and `NOKPROBE_SYMBOL`.

## Control Flow
Restart disables local interrupts, sets the clock/reset block’s checkstop-reset-enable bit, clears machine-check, external-interrupt, and translation bits in MSR to trigger a checkstop reset, performs a readback from the reset block, and panics if the reset sequence fails.

## Dependencies
Depends on CPM2 IMMR mappings from arch headers and low-level PowerPC MSR semantics.

## Integration Points
Used as the `.restart` hook by 82xx board files in this subset.

## Risks
If the hardware reset sequence fails, the kernel panics after destructive MSR changes. The function assumes CPM2 IMMR access is already available.

## Test/Build Signals
Build signals are successful export/linkage of the restart symbol and kprobe exclusion. Runtime validation is successful board reset when invoked.
