# Research: sources/linux/arch/mips/lib/delay.c

## Purpose
- Implements fallback busy-wait delay loops for MIPS platforms that do not supply a custom delay implementation.

## Important APIs/Data Structures
- Exported interfaces are `__delay()`, `__udelay()`, and `__ndelay()`.

## Control Flow
- `__delay()` executes a simple decrement-and-branch loop in assembly.
- `__udelay()` and `__ndelay()` convert time units into loop counts using `raw_current_cpu_data.udelay_val`, `HZ`, and fixed multiplication constants before delegating to `__delay()`.

## Dependencies
- Compiled only when `CONFIG_HAVE_PLAT_DELAY` is not set.
- Depends on per-CPU delay calibration state and MIPS assembly helper macros.

## Integration Points
- Supplies the foundational busy-wait primitives used across low-level drivers and architecture code before richer timers are available.

## Risks
- Delay accuracy depends entirely on `udelay_val` calibration and CPU frequency assumptions, so any timing drift or clock misconfiguration propagates into these waits.

## Test/Build Signals
- Practical signals are stable early-driver timing and correct short busy waits.
- There are no direct logs or tests in this file.
