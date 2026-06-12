# Research: sources/linux/arch/x86/xen/enlighten_hvm.c

## Purpose
Implements the x86 Xen HVM/PVHVM guest initialization path. It sets up shared info mapping, HVM/PVH identification, per-CPU event callback handling, CPU hotplug integration, time/MMU hooks, and selected reboot/crash behavior for non-PV guests.

## Important APIs/Data Structures
- `xen_hvm_init_shared_info()` and `reserve_shared_info()`: allocate and map the Xen shared info page.
- `init_hvm_pv_info()`: identifies Xen version/domain type and initializes Xen feature exposure.
- `DEFINE_IDTENTRY_SYSVEC(sysvec_xen_hvm_callback)`: Xen event-channel callback vector handler.
- `xen_cpu_up_prepare_hvm()` / `xen_cpu_dead_hvm()`: HVM CPU hotplug lifecycle.
- `xen_hvm_guest_init()`: main HVM guest bring-up.
- `x86_hyper_xen_hvm`: hypervisor descriptor for x86 detection/init.

## Control Flow
Detection enters through `xen_platform_hvm()`, which sets the hypercall function and optionally honors `nopv`. The main init path `xen_hvm_guest_init()` skips PV, optionally installs restricted virtio memory access, identifies the Xen mode, reserves and maps shared info, resets/registers vCPU state, initializes panic handling, CPU hotplug, emulated device unplug, IRQ/time/MMU ops, and crash/shutdown handlers. Later `xen_hvm_init_mem_mapping()` converts the early shared-info mapping into its normal virtual address and resets the vCPU0 pointer.

## Dependencies
- Xen HVM/PVH feature interfaces, event channels, memory operations, and HVM hypercalls.
- Common helpers from `enlighten.c`, `irq.c`, `mmu_hvm.c`, time code, and PCI unplug support.
- x86 APIC, ACPI, early memremap, and kexec/crash infrastructure.

## Integration Points
- Registers the HVM hypervisor descriptor used by x86 hypervisor detection.
- Uses common Xen CPU hotplug setup and vCPU registration from `enlighten.c`.
- Hands off to `xen_hvm_init_mmu_ops()`, `xen_hvm_init_time_ops()`, and `xen_unplug_emulated_devices()`.
- PVH late init reclassifies some HVM boots as PVH and adjusts restart/banner state.

## Risks
- Shared-info placement assumes a free RAM page and uses low memory intentionally to avoid EPT large-page splits.
- Callback vector setup is optional and can fail per CPU; warnings indicate partial degradation rather than total abort.
- `nopv` handling has a special PVH exception path and will panic if misused in a true PVH guest.

## Test/Build Signals
- Built with `CONFIG_XEN_PVHVM`.
- Early params `xen_nopv` and `xen_no_vector_callback` alter behavior and are visible integration levers.
- Runtime validation is mainly successful shared-info setup, event callback delivery, and CPU hotplug operation under Xen HVM/PVHVM.
