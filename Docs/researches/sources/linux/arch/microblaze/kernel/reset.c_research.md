# Research: sources/linux/arch/microblaze/kernel/reset.c

## Purpose
Implements the minimal platform reset, halt, shutdown, and power-off hooks for MicroBlaze.

## Important APIs/Data Structures
Defines `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, and `machine_restart(char *cmd)`.

## Control Flow
The shutdown, halt, and power-off paths just log a notice and spin forever. `machine_restart()` calls `do_kernel_restart(cmd)`, delays one second to let a restart hook fire, then logs an emergency failure message and spins if the hook did not reboot the machine.

## Dependencies
Depends on generic reboot helpers and delay routines.

## Integration Points
These functions are the architecture hooks used by the core reboot and power-management paths.

## Risks
Three of the four operations are hard infinite loops unless external firmware or board logic intervenes. If no restart hook is registered, restart degrades into a hang after logging.

## Test/Build Signals
Runtime signal is the printed shutdown/halt/restart message sequence. There are no self-tests in the file.
