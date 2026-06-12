# Research: sources/linux/arch/x86/kernel/cpu/resctrl/ctrlmondata.c

## Purpose
This file implements the architecture-specific write/read path for resctrl control values on x86, plus AMD I/O allocation enablement via `SDCIAE`.

## Important APIs/data structures
- `resctrl_arch_update_one()`: update one `closid`/domain/control-type tuple on the current CPU.
- `resctrl_arch_update_domains()`: push staged configuration across all control domains.
- `resctrl_arch_get_config()`: read cached control state.
- `resctrl_arch_get_io_alloc_enabled()` and `resctrl_arch_io_alloc_enable()`: manage AMD `io_alloc`.
- `struct msr_param`, `struct rdt_hw_ctrl_domain`, `struct rdt_hw_resource` from `internal.h`.

## Control flow
Single updates validate CPU/domain affinity, modify cached `ctrl_val[]`, then invoke the resource-specific MSR writer callback. Bulk updates walk each control domain, scan staged configs across `CDP_NUM_TYPES`, coalesce changed indexes into one `[low, high)` range, and dispatch `rdt_ctrl_update()` on any CPU in the domain mask. I/O allocation enablement toggles `MSR_IA32_L3_QOS_EXT_CFG` bit 1 on every CPU in every control domain and mirrors the state in `sdciae_enabled`.

## Dependencies
- Generic resctrl core staging structures.
- CPU-hotplug locking (`lockdep_assert_cpus_held()`).
- x86 MSR helpers and per-domain IPI helpers.

## Integration points
- Called from resctrl filesystem writes and configuration commit paths.
- Relies on resource descriptors and MSR update callbacks initialized in `core.c`.

## Risks
- Cached control state and hardware state can diverge if IPI/MSR update paths fail unexpectedly.
- Bulk-update range coalescing assumes per-resource contiguous MSR layout.
- Domain iteration must stay synchronized with CPU hotplug rules.

## Test/build signals
- Build signal is straightforward through `CONFIG_X86_CPU_RESCTRL`.
- Runtime signals include correct schema updates via resctrl FS and visible AMD `io_alloc` behavior when supported.
