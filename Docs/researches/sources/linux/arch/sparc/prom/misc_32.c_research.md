# Research: sources/linux/arch/sparc/prom/misc_32.c

## Purpose
Collects miscellaneous SPARC32 PROM services such as reboot, halt, Forth evaluation, PROM command line entry, synchronization hooks, and IDPROM or revision queries.

## Important APIs/Data Structures
- Exposes `prom_reboot()`, `prom_feval()`, `prom_cmdline()`, `prom_halt()`, `prom_setsync()`, `prom_get_idprom()`, `prom_version()`, `prom_getrev()`, and `prom_getprev()`.
- Defines the shared `prom_lock` used by the 32-bit PROM library.

## Control Flow
- Most services take `prom_lock`, call the relevant ROM-vector function, restore current task state, and return or loop forever in the halt path.
- Simple getters query PROM properties or cached PROM revision state.

## Dependencies
- Depends on `romvec`, firmware version state, and auxiliary I/O access for the LED side effect after dropping into PROM command mode.

## Integration Points
- Provides the miscellaneous operational side of the SPARC32 PROM interface used by reboot, debug, and early platform-management paths.

## Risks
- Infinite-loop halt behavior and direct firmware entry mean callers must treat these as terminal or firmware-owned transitions.
- Since `prom_lock` is global, misuse can serialize unrelated PROM services too aggressively.

## Test/Build Signals
- Runtime signals include working reboot or halt operations and correct retrieval of IDPROM and revision information.
