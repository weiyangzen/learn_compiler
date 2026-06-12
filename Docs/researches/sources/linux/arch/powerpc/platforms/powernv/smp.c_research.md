# Research: sources/linux/arch/powerpc/platforms/powernv/smp.c

## Purpose
This file implements PowerNV SMP bring-up, CPU hotplug, and inter-processor interrupt behavior. It bridges generic PowerPC SMP hooks with PowerNV-specific OPAL, XICS, XIVE, and doorbell facilities.

## Important APIs/Data Structures
- `pnv_smp_kick_cpu()` starts or kicks secondaries, including OPAL status queries and `opal_start_cpu()`.
- `pnv_cpu_offline_self()` is the hot-unplug self-stop loop for offline CPUs.
- `pnv_smp_probe()` selects interrupt-controller-specific IPI behavior.
- `pnv_cause_nmi_ipi()` uses OPAL system-reset signaling for NMI-like IPIs.
- `static struct smp_ops_t pnv_smp_ops` publishes the platform SMP operations.

## Control Flow
`pnv_smp_init()` installs `pnv_smp_ops` into `smp_ops` and optionally hooks `ppc_md.system_reset_exception` when OPAL can signal system reset. During probe, `pnv_smp_probe()` initializes either XIVE or XICS and, on doorbell-capable CPUs, wraps or replaces the generic `cause_ipi` implementation.

CPU startup goes through `pnv_smp_kick_cpu()`. If a PACA start flag is already set or OPAL is missing, the code falls back to generic kick logic. Otherwise it queries OPAL thread status, starts inactive CPUs with `opal_start_cpu()`, and refuses unavailable threads.

When hotplug is enabled, `pnv_smp_cpu_disable()` migrates interrupts away and clears online accounting, while `pnv_cpu_offline_self()` enters a carefully controlled offline loop: it disables interrupts, programs LPCR wakeup policy, sleeps in platform idle state, interprets wake reasons from `SRR1`, handles crash-kdump wakeups, and cooperates with core-splitting requests before coming back online.

## Dependencies
- OPAL CPU management and system-reset services.
- XIVE and XICS backends.
- PACA, KVM PPC, doorbell, idle, and kexec support.
- Shared hotplug helpers such as `generic_check_cpu_restart()` and `generic_cpu_die`.

## Integration Points
- Consumed by `pnv_setup_arch()` via `pnv_smp_init()`.
- Provides `ppc_md.system_reset_exception` handling when OPAL reset signaling exists.
- Cooperates with subcore split logic through `cpu_core_split_required()`.

## Risks
- The hotplug offline loop is sensitive to wakeup reason decoding and interrupt-controller state; mistakes can strand CPUs offline or wake spuriously.
- Doorbell and NMI signaling are layered over controller-specific behavior, so fallback semantics depend on firmware and CPU generation.
- CPU bootability intentionally ignores `smt_enabled_at_boot` on POWER8+ to preserve split-core correctness, which may surprise higher layers.

## Test/Build Signals
- Hotplug code is gated by `CONFIG_HOTPLUG_CPU`.
- Crash dump behavior changes under `CONFIG_CRASH_DUMP`.
- Runtime behavior differs across POWER8/POWER9+, XIVE vs XICS, and OPAL token availability.
