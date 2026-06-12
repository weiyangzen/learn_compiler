# Research: sources/linux/arch/arm64/lib/delay.c

## Purpose
This file provides busy-wait delay primitives for ARM64 using the architectural timer counter and optional low-power wait instructions.

## Important APIs/Data Structures
Key APIs are exported `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`. Helper routines `xloops_to_cycles()` and `__delay_cycles()` convert loop counts or time units into stable counter-based cycle targets.

## Control Flow
`__delay()` snapshots the stable virtual counter, then chooses the best waiting strategy: `WFIT/WFET` when the CPU advertises `ARM64_HAS_WFXT`, event-stream `wfe()` when available, and finally a `cpu_relax()` loop. The microsecond and nanosecond helpers just scale inputs into the cycle representation expected by `__delay()`.

## Dependencies
It depends on generic delay/timing infrastructure and the ARM architectural timer interfaces from `<clocksource/arm_arch_timer.h>`. Build inclusion comes from [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
Kernel code that needs short busy waits uses these exported routines. The implementation is also aware of KVM-related counter-offset stability issues through its use of `CNTVCT_EL0` semantics described in the file comment.

## Risks
The main risks are incorrect counter base assumptions, poor behavior if feature detection and actual hardware differ, and long busy waits under interrupt-heavy environments. Delay code is especially sensitive because small arithmetic drift becomes visible everywhere.

## Test/Build Signals
Signals include successful exports, sane short-delay timing relative to the architectural timer, and correct behavior on systems with and without WFxT or event stream support.
