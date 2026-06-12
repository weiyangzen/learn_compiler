# Research: sources/linux/arch/powerpc/platforms/powermac/smp.c

## Purpose
This file implements Power Macintosh SMP support for two hardware families: older PowerSurge systems and newer Core99/G4/G5 systems. It chooses the platform-specific `smp_ops`, brings up secondary CPUs, wires inter-processor interrupts, synchronizes timebases, and provides CPU hotplug offline behavior where supported.

## Important APIs/Data Structures
- `struct smp_ops_t psurge_smp_ops` and `core99_smp_ops`: platform-specific SMP entry points consumed by generic PowerPC SMP code.
- `pmac_setup_smp()`: top-level selector that installs the correct `smp_ops`.
- PowerSurge helpers such as `smp_psurge_probe()`, `smp_psurge_kick_cpu()`, `psurge_set_ipi()`, and `psurge_secondary_ipi_init()`.
- Core99 helpers such as `smp_core99_probe()`, `smp_core99_kick_cpu()`, `smp_core99_setup()`, `smp_core99_give_timebase()`, and `smp_core99_take_timebase()`.
- Shared timebase state: `pmac_tb_freeze`, `timebase`, and `tb_req`.
- Optional hotplug hooks: `smp_core99_cpu_disable()`, `pmac_cpu_offline_self()`, and CPUHP registration in `smp_core99_bringup_done()`.

## Control Flow
- `pmac_setup_smp()` probes for `uni-n`, `u3`, or `u4` nodes to classify the machine as Core99; otherwise on supported 32-bit builds it falls back to PowerSurge and pre-marks extra CPUs as possible.
- PowerSurge flow:
  - `smp_psurge_probe()` maps board registers, distinguishes dual vs quad CPU cards, initializes IPI delivery, maps startup/interrupt registers, and marks non-OF secondary CPUs present.
  - `smp_psurge_kick_cpu()` writes the physical secondary entry point, pulses the IPI/startup register, waits for `cpu_callin_map[]`, and performs software timebase handoff for dual systems.
  - `psurge_ipi_intr()` clears the IPI source and hands work to `smp_ipi_demux()`.
- Core99 flow:
  - `smp_core99_probe()` counts CPU device-tree nodes, initializes platform-function and I2C helpers, chooses a timebase synchronization method, requests MPIC IPIs, and snapshots cache control registers from CPU0.
  - `smp_core99_kick_cpu()` temporarily patches the reset vector to branch to `__secondary_start_pmac_0 + nr * 8`, resets the target CPU, waits briefly, and restores the original vector.
  - `smp_core99_setup_cpu()` restores cache state on secondaries and initializes the local MPIC CPU interface.
  - `smp_core99_bringup_done()` closes any I2C sync bus, conditionally disables absent CPU1 on some G5 systems, and registers hotplug prepare/online callbacks.
- Timebase synchronization is either hardware-assisted through I2C/platform function/GPIO or downgraded to generic software sync by swapping the `give_timebase`/`take_timebase` hooks.
- Hotplug offline loops diverge by bitness: 32-bit offlines via `low_cpu_offline_self()`, while 64-bit CPUs park in repeated `power4_idle()` NAP.

## Dependencies
- Generic Linux SMP/CPU hotplug infrastructure, interrupt APIs, irq domains, and PowerPC MMU/cache helpers.
- PowerMac platform services from `pmac.h`, `pmac_call_feature()`, platform functions, low-level I2C, and MPIC support.
- Device tree lookups for hardware classification and timebase synchronization resources.
- Architecture-specific helpers like `patch_branch()`, `patch_uint()`, `set_tb()`, `get_tb()`, `power4_idle()`, and `low_cpu_offline_self()`.

## Integration Points
- Installs `smp_ops`, which affects the entire platform SMP lifecycle.
- Uses MPIC for Core99 IPIs and a custom irq domain plus board registers for PowerSurge IPIs.
- Coordinates with PowerMac I2C and platform-function frameworks for hardware timebase freeze/unfreeze.
- Hooks CPU hotplug through `cpuhp_setup_state_nocalls()` and exposes `cpu_offline_self` through `smp_ops`.
- Influences power-saving behavior by disabling `powersave_nap` on unsupported 32-bit Core99 systems.

## Risks
- Startup and timebase synchronization depend on fragile board-specific register pokes and reset-vector patching; failures can wedge CPU bringup.
- Several paths panic on failed hardware timebase freeze operations, especially the I2C clock-chip synchronization paths.
- PowerSurge support compensates for missing device-tree CPU nodes manually; mismatches between firmware view and hardware can produce incorrect CPU masks.
- Hotplug offline behavior on 64-bit systems intentionally leaves the CPU in a low-power loop, so wakeup correctness depends on interrupt routing and decrementer safety.

## Test/Build Signals
- Built as part of the PowerMac platform sources; many paths are gated by `CONFIG_PPC_PMAC32_PSURGE`, `CONFIG_PPC64`, and `CONFIG_HOTPLUG_CPU`.
- Uses `__init`, `machine` startup hooks, and `smp_ops` registration rather than standalone tests.
- Progress callbacks via `ppc_md.progress` provide firmware/console bringup breadcrumbs during early SMP initialization.

