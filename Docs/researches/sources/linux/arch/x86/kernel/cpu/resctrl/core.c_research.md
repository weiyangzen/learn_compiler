# Research: sources/linux/arch/x86/kernel/cpu/resctrl/core.c

## Purpose
This is the main x86 resctrl architecture backend. It defines the resource inventory, discovers hardware capabilities, initializes vendor-specific resource semantics, manages resctrl domain lifetime across CPU hotplug, and bridges generic resctrl core code to x86 MSR/CPUID operations.

## Important APIs/data structures
- Global state:
  - `DEFINE_PER_CPU(struct resctrl_pqr_state, pqr_state)`
  - `struct rdt_hw_resource rdt_resources_all[RDT_NUM_RESOURCES]`
  - `bool rdt_alloc_capable`
  - `domain_list_lock`
- Resource discovery and setup:
  - `resctrl_arch_get_resource()`
  - `resctrl_arch_system_num_rmid_idx()`
  - `resctrl_cpu_detect()`
  - `resctrl_arch_late_init()`
- Domain lifecycle:
  - `domain_add_cpu_*()` / `domain_remove_cpu_*()`
  - `resctrl_arch_online_cpu()` / `resctrl_arch_offline_cpu()`
- MSR update path:
  - `rdt_ctrl_update()`
  - `cat_wrmsr()`, `mba_wrmsr_intel()`, `mba_wrmsr_amd()`

## Control flow
Boot-time late init assigns resource IDs, initializes vendor defaults, applies quirks, and discovers allocation/monitoring capabilities from CPUID and model-specific logic. If any resctrl feature exists, it registers CPU hotplug callbacks and invokes generic `resctrl_init()`.

On CPU online/offline, the file walks all capable resources and adds or removes control/monitor domains. Domain creation allocates x86-private wrapper objects, populates CPU masks, initializes control arrays or MBM state, and notifies generic resctrl code. Domain destruction reverses that flow and synchronizes RCU before freeing memory.

For allocation resources, resource-specific MSR writers program CAT/MBA state. For monitoring resources, the file defers to `monitor.c` for L3 domains and to Intel AET support for package telemetry domains. Mount-time `resctrl_arch_pre_mount()` handles late AET event discovery by enabling package monitor domains after generic resctrl setup.

## Dependencies
- Generic resctrl core APIs and iterators.
- CPU hotplug, RCU, cpumask, and synchronization primitives.
- x86 CPUID/MSR accessors and vendor/model identifiers.
- `monitor.c`, `rdtgroup.c`, `ctrlmondata.c`, and optional `intel_aet.c`.

## Integration points
- Supplies the x86 implementation behind generic resctrl FS operations.
- Connects to scheduler/task association through per-CPU `pqr_state`.
- Exposes resources like L2/L3 CAT, MBA/SMBA, L3 monitoring, and package telemetry depending on hardware and config.
- Hotplug callbacks keep resctrl domain topology aligned with CPU availability.

## Risks
- Domain lifetime is subtle: domain lists are RCU-visible while creation/destruction runs under `domain_list_lock` and CPU hotplug constraints.
- Vendor-specific resource interpretation is concentrated here; incorrect CPUID/MSR assumptions affect the whole subsystem.
- Quirk handling and mount-time late AET enablement create ordering complexity.
- Default control values and cached hardware state must stay synchronized with generic resctrl expectations.

## Test/build signals
- Built when `CONFIG_X86_CPU_RESCTRL` is enabled.
- Runtime signals include boot logs such as `L3 allocation detected` or monitoring detection lines, proper resctrl FS mount behavior, and correct hotplug resilience.
