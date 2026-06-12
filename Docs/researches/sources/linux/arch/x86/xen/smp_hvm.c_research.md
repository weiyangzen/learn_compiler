# Research: sources/linux/arch/x86/xen/smp_hvm.c

## Purpose
Implements the HVM-specific Xen SMP callbacks used when x86 guests run with hardware virtualization rather than paravirtualized CPU startup paths.

## Important APIs/Data Structures
- Key defined entry points: `xen_hvm_smp_prepare_boot_cpu`, `xen_hvm_smp_prepare_cpus`, `xen_hvm_cleanup_dead_cpu`, `xen_hvm_smp_init`.

## Control Flow
- The file is organized around these implementation entry points, generally in declaration order: `xen_hvm_smp_prepare_boot_cpu` -> `xen_hvm_smp_prepare_cpus` -> `xen_hvm_cleanup_dead_cpu` -> `xen_hvm_smp_init`.
- Important downstream operations visible in the code include calls such as `smp_processor_id`, `native_smp_prepare_boot_cpu`, `xen_vcpu_setup`, `xen_hvm_init_time_ops`, `xen_init_spinlocks`, `native_smp_prepare_cpus`, `xen_smp_intr_init`, `xen_init_lock_cpu`, which shows where this file hands work off to lower layers or common kernel helpers.

## Dependencies
- Direct header dependencies: `linux/thread_info.h`, `asm/smp.h`, `xen/events.h`, `xen-ops.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_HOTPLUG_CPU`, `CONFIG_PARAVIRT_SPINLOCKS`.

## Integration Points
- Integration is centered on Xen shared headers and hypervisor ABI definitions, tying this file into the Xen guest support stack.
- Architecture integration is visible through `asm/` headers, which bind this file to Xtensa or x86 low-level contracts such as page tables, traps, atomics, cache handling, or boot ABI.
- Concrete function entry points in this file are the runtime integration surface for neighboring architecture code and generic kernel subsystems.

## Risks
- The implementation depends on Xen hypercall/shared-memory contracts; mismatched expectations can fail at runtime even when compilation succeeds.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so integration risk is partly in build-time selection rather than local logic.
- Concurrency and interrupt-context assumptions matter here; ordering bugs would likely appear only under SMP or high interrupt pressure.

## Test/Build Signals
- Build success depends on the included architecture and kernel headers resolving cleanly: `linux/thread_info.h`, `asm/smp.h`, `xen/events.h`, `xen-ops.h`.
- The presence of concrete entry points means compile coverage is tied to the surrounding config objects; notable symbols are `xen_hvm_smp_prepare_boot_cpu`, `xen_hvm_smp_prepare_cpus`, `xen_hvm_cleanup_dead_cpu`, `xen_hvm_smp_init`.
- Configuration gating is visible in this file through `CONFIG_HOTPLUG_CPU`, `CONFIG_PARAVIRT_SPINLOCKS`.
