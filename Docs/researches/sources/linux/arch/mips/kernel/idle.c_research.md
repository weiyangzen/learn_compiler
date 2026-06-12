# Research: sources/linux/arch/mips/kernel/idle.c

## Purpose
This file selects and exposes the CPU-specific idle `wait` implementation for MIPS processors. It encapsulates ISA quirks, errata workarounds, and boot-time disabling logic so the generic idle loop can sleep the core safely.

## Important APIs/Data Structures
- `void (*cpu_wait)(void)` is the exported idle hook used by `arch_cpu_idle()`.
- CPU-specific implementations include `r3081_wait()`, `r4k_wait_irqoff()`, `rm7k_wait_irqoff()`, and `au1k_wait()`.
- `check_wait()` is the main policy function, and `wait_disable()` parses the `nowait` boot flag.

## Control Flow
- Boot may set `nowait` through `__setup("nowait", ...)`, forcing `check_wait()` to leave `cpu_wait` unset.
- `check_wait()` examines ISA revision, processor type, config registers, and known errata to select the safest idle primitive.
- `arch_cpu_idle()` simply calls `cpu_wait()` if one was selected.
- Under `CONFIG_CPU_IDLE`, `mips_cpuidle_wait_enter()` wraps the same path for cpuidle drivers.

## Dependencies
- Uses CPU identification data from `current_cpu_data`, CP0 register helpers, and the externally defined assembly symbol `r4k_wait`.
- Depends on many CPU model constants and config bits from MIPS CPU headers.

## Integration Points
- Feeds both the generic arch idle path and optional cpuidle support.
- The chosen implementation affects interrupt latency, power behavior, and reschedule semantics across the system.

## Risks
- `wait` semantics vary significantly by CPU; choosing the wrong variant can hang the core or miss wakeups.
- Several branches encode silicon-erratum knowledge, so regressions may only surface on specific legacy CPUs.

## Test/Build Signals
- Boot logs can show the `nowait` override and selected behavior indirectly through power/idle behavior.
- Runtime validation requires idle/wakeup testing on affected CPU families, especially R6, RM7000, Alchemy, 74K, and MT-capable parts.
