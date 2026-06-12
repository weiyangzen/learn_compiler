# Research: sources/linux/arch/powerpc/include/asm/ppc4xx.h

## Purpose
Provides the minimal public reset hook for PPC4xx platforms.

## Important APIs/data structures
The only exported interface is `ppc4xx_reset_system(char *cmd)`, marked `__noreturn` to indicate that successful execution does not return to the caller.

## Control flow
There is no inline logic here. Reboot or fatal-reset paths call the platform implementation, optionally passing a command string, and then execution terminates through the board-specific reset mechanism.

## Dependencies
This header depends on the out-of-line PPC4xx reset implementation and on compiler support for the `__noreturn` attribute provided by kernel headers included elsewhere.

## Integration points
It is consumed by PPC4xx machine restart code and any platform logic that needs a direct architecture-specific reset primitive rather than a generic restart notifier path.

## Risks
The interface is intentionally tiny, so all semantics live outside the header. Incorrect assumptions about whether `cmd` is interpreted, ignored, or passed to firmware can lead to platform-specific reboot differences.

## Test/build signals
Build validation is simply that PPC4xx kernels resolve the symbol correctly. Runtime validation requires that reboot requests actually reset the machine and never return into the caller path.
