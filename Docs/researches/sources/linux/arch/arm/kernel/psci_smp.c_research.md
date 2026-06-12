# Research: sources/linux/arch/arm/kernel/psci_smp.c

## Purpose
This file implements the ARM SMP backend that boots and hotplugs CPUs through PSCI firmware calls.

## Important APIs/data structures
- `psci_boot_secondary()`: starts a secondary CPU through `psci_ops.cpu_on`.
- Hotplug helpers: `psci_cpu_disable()`, `psci_cpu_die()`, `psci_cpu_kill()`.
- `psci_smp_available()`: reports whether PSCI CPU-on exists.
- Exported ops table: `psci_smp_ops`.

## Control flow
Secondary boot resolves the physical entry address for `secondary_startup` and invokes `psci_ops.cpu_on()` with the target CPU’s logical-map MPIDR. The hotplug disable path rejects offlining when `CPU_OFF` is missing or Trusted OS residency forbids shutdown. `psci_cpu_die()` issues `cpu_off()` and panics if firmware returns. `psci_cpu_kill()` polls `affinity_info()` up to ten times to verify the target CPU reached OFF state.

## Dependencies
- Firmware-facing PSCI operations from `<linux/psci.h>` and `<asm/psci.h>`.
- CPU logical map and SMP interfaces from `<asm/smp_plat.h>` and `<linux/smp.h>`.
- Optional XIP address translation path under `CONFIG_XIP_KERNEL`.

## Integration points
- Selected by `setup.c` when DT/firmware indicates PSCI-backed SMP is available.
- Feeds into the generic ARM `smp.c` orchestration through `struct smp_operations`.

## Risks
- Firmware contracts dominate correctness; wrong entry addresses or firmware bugs prevent CPU bring-up or teardown.
- `cpu_die()` is not allowed to return, so a return indicates severe platform/firmware failure.
- Hotplug kill verification is best-effort and timing-sensitive.

## Test/build signals
- Build/runtime behavior depends on `CONFIG_HOTPLUG_CPU`, `CONFIG_XIP_KERNEL`, and presence of PSCI firmware.
- Useful runtime signals are successful secondary CPU online/offline transitions and PSCI-related log messages such as `CPU%d killed.` or shutdown warnings.
