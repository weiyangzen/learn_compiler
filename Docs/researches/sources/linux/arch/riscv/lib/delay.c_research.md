# Research: sources/linux/arch/riscv/lib/delay.c

## Purpose
Provides cycle-based delay primitives `__delay`, `udelay`, and `ndelay` for RISC-V.

## Important APIs/data structures
- `__delay(unsigned long cycles)`: busy-waits using `get_cycles()`.
- `udelay(unsigned long usecs)` and `ndelay(unsigned long nsecs)`: public delay APIs.
- Constants `UDELAY_MULT/SHIFT` and `NDELAY_MULT/SHIFT`.

## Control flow
- `__delay` snapshots the cycle counter and spins until enough cycles have elapsed.
- `udelay` uses a scaled `lpj_fine` formula for short delays and a direct `riscv_timebase` conversion for larger delays.
- `ndelay` always uses the scaled-multiply path.

## Dependencies
- `get_cycles()`, `cpu_relax()`, `lpj_fine`, `HZ`, and `riscv_timebase`.

## Integration points
- Standard architecture delay backend used by generic kernel code and drivers.

## Risks
- Accuracy depends on calibrated loop/cycle inputs and stable timebase assumptions.
- The short-delay scaling constants are bounded by comments and compile-time `HZ` checks; changing those invariants risks overflow or inaccuracy.

## Test/build signals
- Build signal is unconditional export of all three functions.
- Runtime signal is acceptable delay calibration and device-driver timing stability.
