# Research: sources/linux/tools/perf/arch/arm64/util/tsc.c

## Purpose
- Provides the arm64 implementation of perf's `rdtsc()` helper by reading the virtual counter register.

## Important APIs/Data Structures
- `rdtsc()` returns `cntvct_el0` as a `u64`.
- Inline assembly `mrs %0, cntvct_el0` performs the counter read.

## Control Flow
- The helper reads the register into a local variable and returns it.
- There is no scaling, masking, or frequency conversion in this layer.

## Dependencies
- Depends on the architecture allowing EL0 reads of `cntvct_el0`.
- Used through the generic `util/tsc.h` interface.

## Integration Points
- Supplies timestamp references for auxtrace implementations such as HiSilicon PTT.
- Provides an arm64 counterpart to x86-style TSC reads within perf tools.

## Risks
- Older Arm systems may expose counters narrower than 64 bits, so consumers must respect short-counter capabilities.
- This function returns raw counter ticks, not nanoseconds.

## Test/Build Signals
- Build signal is successful arm64 assembly compilation.
- Runtime signal is monotonic-looking reference values where perf expects raw counter reads.
