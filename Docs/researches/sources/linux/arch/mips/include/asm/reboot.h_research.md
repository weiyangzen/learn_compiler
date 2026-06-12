# Research: sources/linux/arch/mips/include/asm/reboot.h

## Purpose
This header exposes the machine-specific reboot and halt hooks used by generic restart/shutdown paths on MIPS.

## Important APIs/Data Structures
It declares two global function pointers: `_machine_restart(char *command)` and `_machine_halt(void)`.

## Control Flow
There is no local logic. Platform code assigns these function pointers to the correct implementation, and higher-level reboot code calls through them when the machine is asked to restart or halt.

## Dependencies
The header is intentionally minimal and has no includes. Its dependency is the external platform code that installs valid handlers.

## Integration Points
The function pointers form the handoff from generic kernel shutdown logic to board-specific reset or power-down sequencing.

## Risks
Because these are raw globals, misuse is simple: an unset or mis-set function pointer would break restart or halt behavior. The header does not provide defaults or safety checks.

## Test/Build Signals
Build success only confirms the declarations exist. Runtime confidence depends on platforms assigning these hooks during boot and on restart/halt actions reaching the expected board-specific behavior.
