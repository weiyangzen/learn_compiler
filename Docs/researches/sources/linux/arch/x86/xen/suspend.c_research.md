# Research: sources/linux/arch/x86/xen/suspend.c

## Purpose
Coordinates shared Xen suspend and resume entry points for x86 guests and dispatches to PV or HVM specific suspend implementations.

## Important APIs/Data Structures
- Key defined entry points: `xen_arch_pre_suspend`, `xen_arch_post_suspend`, `xen_vcpu_notify_restore`, `xen_vcpu_notify_suspend`, `xen_arch_resume`, `xen_arch_suspend`.

## Control Flow
- The file is organized around these implementation entry points, generally in declaration order: `xen_arch_pre_suspend` -> `xen_arch_post_suspend` -> `xen_vcpu_notify_restore` -> `xen_vcpu_notify_suspend` -> `xen_arch_resume` -> `xen_arch_suspend`.
- Important downstream operations visible in the code include calls such as `DEFINE_PER_CPU`, `xen_save_time_memory_area`, `xen_pv_domain`, `xen_pv_pre_suspend`, `xen_pv_post_suspend`, `xen_hvm_post_suspend`, `xen_restore_time_memory_area`, `boot_cpu_has`, which shows where this file hands work off to lower layers or common kernel helpers.

## Dependencies
- Direct header dependencies: `linux/types.h`, `linux/tick.h`, `linux/percpu-defs.h`, `xen/xen.h`, `xen/interface/xen.h`, `xen/grant_table.h`, `xen/events.h`, `asm/cpufeatures.h`, `asm/msr-index.h`, `asm/xen/hypercall.h`.

## Integration Points
- Integration is centered on Xen shared headers and hypervisor ABI definitions, tying this file into the Xen guest support stack.
- Architecture integration is visible through `asm/` headers, which bind this file to Xtensa or x86 low-level contracts such as page tables, traps, atomics, cache handling, or boot ABI.
- Concrete function entry points in this file are the runtime integration surface for neighboring architecture code and generic kernel subsystems.

## Risks
- The implementation depends on Xen hypercall/shared-memory contracts; mismatched expectations can fail at runtime even when compilation succeeds.

## Test/Build Signals
- Build success depends on the included architecture and kernel headers resolving cleanly: `linux/types.h`, `linux/tick.h`, `linux/percpu-defs.h`, `xen/xen.h`, `xen/interface/xen.h`, `xen/grant_table.h`.
- The presence of concrete entry points means compile coverage is tied to the surrounding config objects; notable symbols are `xen_arch_pre_suspend`, `xen_arch_post_suspend`, `xen_vcpu_notify_restore`, `xen_vcpu_notify_suspend`, `xen_arch_resume`.
