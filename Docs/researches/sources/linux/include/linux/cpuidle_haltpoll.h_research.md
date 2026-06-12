# Research: sources/linux/include/linux/cpuidle_haltpoll.h

## Purpose
This header abstracts architecture hooks for halt-poll cpuidle support. It lets generic haltpoll code enable or disable architecture-specific behavior per CPU.

## Important APIs/data structures
The public functions are `arch_haltpoll_enable(unsigned int cpu)` and `arch_haltpoll_disable(unsigned int cpu)`. When `CONFIG_ARCH_CPUIDLE_HALTPOLL` is enabled they are provided by `asm/cpuidle_haltpoll.h`; otherwise they are inline no-ops.

## Control flow
Generic cpuidle haltpoll code calls enable during per-CPU setup or online transitions and disable during teardown or policy changes. In unsupported builds, the calls intentionally do nothing.

## Dependencies
The only conditional dependency is the architecture header selected by `CONFIG_ARCH_CPUIDLE_HALTPOLL`.

## Integration points
It integrates cpuidle haltpoll drivers with architecture-specific CPU idle controls, commonly for virtualization-oriented polling idle states.

## Risks
Callers must not assume architecture behavior occurred unless the config is enabled. Architecture implementations must be safe across CPU hotplug and per-CPU idle transitions.

## Test/build signals
Build coverage needs both architecture haltpoll-enabled and stub configurations. Runtime signals include per-CPU enable/disable calls during haltpoll driver registration and CPU hotplug.
