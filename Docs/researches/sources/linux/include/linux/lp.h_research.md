# Research: sources/linux/include/linux/lp.h

## Purpose
Defines kernel-side structures and constants for the parallel printer (`lp`) driver.

## Important APIs/Data Structures
Port mapping constants include `LP_PARPORT_UNSPEC`, `LP_PARPORT_AUTO`, `LP_PARPORT_OFF`, and `LP_PARPORT_NONE`. Macros index `lp_table` fields such as flags, timeouts, waits, IRQ, stats, and base address. `struct lp_struct` stores parport device state, buffers, wait queues, mutex, timeout, mode data, and optional statistics. Hardware control bits include `LP_PINTEN`, `LP_PSELECP`, `LP_PINITP`, `LP_PAUTOLF`, and `LP_PSTROBE`.

## Control Flow
The header itself has no functions. Driver code uses the macros to access per-minor state, waits on queues for printer readiness/data, manipulates control bits, and uses mutex protection around port access.

## Dependencies
Includes wait queues, mutexes, and UAPI parallel-printer definitions.

## Integration Points
Integrates with the parport subsystem through `struct pardevice` and port fields. UAPI constants connect ioctl/user behavior to driver state.

## Risks
Several macros assume a global `lp_table` and valid minor index. Hardware control signals have inversion/active-low semantics, so bit writes are easy to misinterpret.

## Test/Build Signals
Build coverage comes from the `lp` driver. Runtime signals include device probing, IRQ or polled operation, correct strobe/reset behavior, and user-visible printing/ioctl behavior.
