# Research: sources/linux/arch/x86/xen/enlighten.c

## Purpose
Holds the x86 Xen common guest infrastructure shared across PV, HVM, and PVH paths. It manages hypercall dispatch selection, vCPU info registration/restore, Xen version/banner reporting, panic and reboot behavior, vCPU pinning, and the bookkeeping for extra memory ranges.

## Important APIs/Data Structures
- `DEFINE_STATIC_CALL(xen_hypercall, xen_hypercall_hvm)`: runtime-selected hypercall entrypoint.
- Per-CPU state `xen_vcpu`, `xen_vcpu_info`, and `xen_vcpu_id`.
- `xen_cpuhp_setup()`: installs shared Xen CPU hotplug stages.
- `xen_vcpu_setup()`, `xen_vcpu_restore()`, and `xen_vcpu_info_reset()`: manage Xen's registered vCPU info mappings.
- `xen_reboot()`, `xen_emergency_restart()`, and panic notifier setup.
- `xen_add_extra_mem()` and `arch_xen_unpopulated_init()`: manage extra/unpopulated memory regions exposed by Xen.

## Control Flow
Early detection code chooses the vendor-specific hypercall thunk through `xen_hypercall_setfunc()` or `__xen_hypercall_setfunc()`. During guest initialization, mode-specific code from other files relies on this file to register vCPU info and CPU hotplug callbacks. Restore paths reprogram shared info and runstate data via `xen_vcpu_restore()`. Panic/reboot flows route through Xen shutdown hypercalls, while extra-memory helpers accumulate reserved PFN regions for later balloon/unpopulated-memory handling.

## Dependencies
- Xen hypercalls for versioning, vCPU operations, scheduler shutdown/pin override, and shared info.
- Common x86 CPU hotplug, panic notifier, console, and memblock infrastructure.

## Integration Points
- `enlighten_pv.c` and `enlighten_hvm.c` call into this file for shared vCPU setup, panic handling, and pinning.
- `p2m.c` and PVH extra-memory logic consume `xen_add_extra_mem()` data.
- Global Xen state such as `xen_domain_type`, `xen_start_info`, and `HYPERVISOR_shared_info` is defined here.

## Risks
- vCPU registration is explicitly one-shot per CPU for HVM/PVHVM; bad sequencing causes `panic()`.
- Reboot/panic paths assume Xen hypercalls remain usable under failure conditions.
- vCPU pinning intentionally degrades on hypervisor capability or permission failures and warns instead of hard failing.

## Test/Build Signals
- Built unconditionally within the x86 Xen subtree.
- Uses `early_param("xen_legacy_crash", ...)`, exported symbols, and numerous `BUG/WARN/panic` checks as runtime validation hooks.
- Successful Xen boot generally exercises banner, vCPU registration, and shutdown integration from this file.
