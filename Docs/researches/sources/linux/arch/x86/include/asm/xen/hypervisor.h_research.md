# Research: sources/linux/arch/x86/include/asm/xen/hypervisor.h

## Purpose
Defines Linux-side Xen hypervisor state discovery and a few x86 helper APIs for PVH setup, CPU hotplug registration, lazy-mode batching, and Xen capability sanitization.

## Important APIs/Data Structures
Important items are the exported globals `HYPERVISOR_shared_info` and `xen_start_info`, `xen_cpuid_base()`, `xen_initdom_restore_msi()`, `xen_pvh_init()`, `mem_map_via_hcall()`, `enum xen_lazy_mode`, `enter_lazy()`, `leave_lazy()`, `xen_get_lazy_mode()`, and `xen_sanitize_proc_cap_bits()`.

## Control Flow
The main inline control flow is Xen lazy-mode state tracking. `enter_lazy()` and `leave_lazy()` enforce per-CPU state transitions with `BUG_ON` guards to batch MMU or CPU operations safely. Hypervisor discovery is a small CPUID-based lookup that searches for the Xen signature.

## Dependencies
Includes `asm/bug.h` and `asm/processor.h`, uses per-CPU state, and depends on boot structures such as `boot_params` and Xen shared/start info structures defined elsewhere.

## Integration Points
Bridges arch/x86 boot and runtime code to Xen PVH/PV initialization, MSI restoration for dom0, CPU hotplug hooks, and ACPI proc capability filtering in Xen dom0 builds.

## Risks
The lazy-mode state machine is brittle because mismatched enter/leave pairs trip `BUG_ON` or leave batched operations unflushed. Incorrect CPUID base detection or dom0 feature sanitization would misrepresent Xen capabilities to the kernel.

## Test/Build Signals
Build signal is configuration gating on `CONFIG_XEN_*`, `CONFIG_PVH`, `CONFIG_HOTPLUG_CPU`, and ACPI/dom0 combinations. Runtime signal is correct Xen boot, CPU hotplug behavior, and safe batching of MMU/CPU operations.
