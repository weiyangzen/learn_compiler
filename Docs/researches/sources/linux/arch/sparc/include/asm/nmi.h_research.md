# Research: sources/linux/arch/sparc/include/asm/nmi.h

## Purpose
Declares SPARC NMI and NMI-watchdog control interfaces.

## Important APIs/Data Structures
- Initialization and rate adjustment: `nmi_init()`, `nmi_adjust_hz()`.
- IRQ-side handler `perfctr_irq(int irq, struct pt_regs *regs)`.
- Global `atomic_t nmi_active`.
- Start/stop hooks `start_nmi_watchdog()` and `stop_nmi_watchdog()`.

## Control Flow
Boot initializes NMI support, perf-counter interrupts can be routed into `perfctr_irq`, and watchdog control paths start or stop the NMI watchdog across CPUs.

## Dependencies
- Depends on `struct pt_regs` and atomic types supplied by consumers/includes.

## Integration Points
Watchdog, performance-counter interrupt handling, and system lockup detection use this interface.

## Risks
NMI code is highly sensitive to ordering and frequency changes. Bad watchdog handling can cause false positives or mask real lockups.

## Test/Build Signals
Build signal is successful watchdog/perf code compilation. Runtime signals are functioning NMI watchdog interrupts and tunable watchdog frequency.
