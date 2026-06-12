# Research: sources/linux/arch/x86/xen/xen-ops.h

## Purpose
Declares shared x86 Xen operations, data hooks, and helper interfaces consumed across Xen setup, SMP, suspend, time, and low-level support files.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `xen_entry_SYSENTER_compat`, `xen_entry_SYSCALL_64`, `xen_entry_SYSCALL_compat`, `xen_copy_trap_info`, `DECLARE_PER_CPU_ALIGNED`, `DECLARE_PER_CPU`, `xen_setup_mfn_list_list`, `xen_build_mfn_list_list`.
- Important data structures mentioned here include `struct trap_info`, `struct vcpu_info`, `struct start_info`, `struct shared_info`, `struct dom0_vga_console_info`, `struct screen_info`, `struct boot_params`, `struct page`.
- Important macros/constants include `XEN_OPS_H`, `EXTRA_MEM_RATIO`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.
- The implementation also relies on macro-style helpers such as `DECLARE_PER_CPU_ALIGNED`, `DECLARE_PER_CPU`, `EXTRA_MEM_RATIO`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/init.h`, `linux/clocksource.h`, `linux/irqreturn.h`, `linux/linkage.h`, `xen/interface/xenpmu.h`, `xen/xen-ops.h`, `asm/page.h`, `trace/events/xen.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_X86_64`, `CONFIG_SMP`, `CONFIG_PARAVIRT_SPINLOCKS`, `CONFIG_XEN_DOM0`, `CONFIG_XEN_EFI`, `CONFIG_XEN_PV`, `CONFIG_XEN_PVHVM`, `CONFIG_XEN_HAVE_VPMU`.
- The file directly references Xen hypervisor interfaces such as `HYPERVISOR_shared_info`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.
- Integration is centered on Xen headers and hypervisor ABI definitions, tying this file into the Xen guest support stack.

## Risks
- The implementation depends on Xen hypercall or shared-state contracts; ABI drift or state mismatches can fail only at runtime.
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/init.h`, `linux/clocksource.h`, `linux/irqreturn.h`, `linux/linkage.h`, `xen/interface/xenpmu.h`, `xen/xen-ops.h`.
- Compile-time behavior is steered by local macros such as `XEN_OPS_H`, `EXTRA_MEM_RATIO`.
- Configuration sensitivity is visible through `CONFIG_X86_64`, `CONFIG_SMP`, `CONFIG_PARAVIRT_SPINLOCKS`, `CONFIG_XEN_DOM0`, `CONFIG_XEN_EFI`, `CONFIG_XEN_PV`.
