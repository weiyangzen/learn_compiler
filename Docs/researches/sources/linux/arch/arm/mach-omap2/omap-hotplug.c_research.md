# Research: sources/linux/arch/arm/mach-omap2/omap-hotplug.c

## Purpose
Implements OMAP4 CPU-hotplug backend operations, mainly the offline CPU park loop and a trivial kill acknowledgment.

## Important APIs/Data Structures
- `void omap4_cpu_die(unsigned int cpu)` parks a CPU in low power until a valid wake event occurs.
- `int omap4_cpu_kill(unsigned int cpu)` reports kill success.

## Control Flow
`omap4_cpu_die()` clears the AuxCoreBoot0 release status through secure APIs or direct MMIO, then loops forever calling `omap4_hotplug_cpu(cpu, PWRDM_POWER_OFF)`. After each wakeup it re-reads AuxCoreBoot0 to determine whether the current CPU was intentionally released; if so, the loop exits back to the SMP bring-up path, otherwise it logs a spurious wakeup and re-enters low power. `omap4_cpu_kill()` simply returns `1`, satisfying generic hotplug/kexec expectations.

## Dependencies
- Wakeupgen register base from `omap_get_wakeupgen_base()`.
- Secure-monitor helpers `omap_modify_auxcoreboot0()` and `omap_read_auxcoreboot0()`.
- Low-power hotplug primitive `omap4_hotplug_cpu()` from `omap-mpuss-lowpower.c`.
- SMP core helper `smp_processor_id()`.

## Integration Points
- Wired into `omap4_smp_ops` in `omap-smp.c` under `CONFIG_HOTPLUG_CPU`.
- Depends on wakeupgen and secure infrastructure being initialized before hotplug use.

## Risks
- The die loop assumes wakeups can be classified solely by AuxCoreBoot release bits; any firmware mismatch can create endless park/wake cycles.
- `omap4_cpu_kill()` does not verify hardware state, so generic code gets an optimistic answer even if teardown failed.

## Test/Build Signals
- Runtime logging of secure clear failures and spurious wakeups is the main diagnostic surface.
- Built only when SMP/hotplug support is enabled for OMAP4-class systems.
