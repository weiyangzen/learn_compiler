# Research: sources/linux/arch/x86/xen/mmu_hvm.c

## Purpose
Adds HVM-specific MMU hooks on top of the generic Xen x86 MMU layer, especially for pagetable teardown notification and vmcore filtering of ballooned/MMIO pages.

## Important APIs/Data Structures
- `xen_vmcore_pfn_is_ram()`: `CONFIG_PROC_VMCORE` callback that checks Xen's view of a crashed kernel PFN.
- `xen_hvm_exit_mmap()`: notifies Xen when a userspace pagetable is dying via `HVMOP_pagetable_dying`.
- `xen_hvm_init_mmu_ops()`: installs the HVM `exit_mmap` hook if supported and registers the vmcore callback.

## Control Flow
Initialization probes support for `HVMOP_pagetable_dying`. If present, it assigns `pv_ops.mmu.exit_mmap = xen_hvm_exit_mmap`. In crash-dump builds it also registers `xen_vmcore_cb`, which later asks Xen whether a PFN belonged to RAM or device-model MMIO when vmcore data is read.

## Dependencies
- Xen HVM hypercalls and memory-type definitions.
- Generic mm teardown hooks and optional vmcore infrastructure.

## Integration Points
- Called from `enlighten_hvm.c` during HVM guest initialization.
- Hooks into generic `pv_ops.mmu.exit_mmap` and vmcore callback registration.

## Risks
- Hypercall failures during pagetable-dying notification are only warned, not retried.
- The vmcore callback defaults to treating unknown failures as RAM, favoring crash-dump continuity over strict correctness.

## Test/Build Signals
- Built with `CONFIG_XEN_PVHVM`.
- Behavior is visible during process teardown in HVM guests and when collecting crash dumps with `CONFIG_PROC_VMCORE`.
