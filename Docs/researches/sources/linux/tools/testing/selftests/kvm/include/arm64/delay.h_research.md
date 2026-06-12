# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/delay.h

## Purpose
This header provides simple busy-wait delay helpers for arm64 KVM guest selftests using the virtual generic timer counter.

## Important APIs/Data Structures
- `__delay(u64 cycles)` spins until the virtual counter advances by the requested cycle count.
- `udelay(unsigned long usec)` converts microseconds to cycles and calls `__delay()`.

## Control Flow
`__delay()` reads the starting virtual counter with `timer_get_cntct(VIRTUAL)` and loops with `cpu_relax()` until elapsed cycles reach the target. `udelay()` uses `usec_to_cycles()` from `arch_timer.h`.

## Dependencies
The header depends on `arch_timer.h` for timer conversion and counter access, and indirectly on processor helpers for `cpu_relax()`.

## Integration Points
Guest tests can include this file when they need a polling delay without host interaction or sleeping. It is timer-frequency aware because it delegates conversion to `arch_timer.h`.

## Risks
The delay is a busy wait and consumes vCPU time. Accuracy depends on the virtual counter frequency and scheduling; host preemption can lengthen observed wall-clock delay.

## Test/Build Signals
There is no standalone executable. Build success requires `arch_timer.h` and processor helpers; runtime correctness is implicit in tests that rely on `udelay()`.
