# Research: sources/linux/arch/x86/hyperv/hv_vtl.c

## Purpose
This file implements Hyper-V Virtual Trust Level mode support on x86, including platform feature suppression, AP bring-up in VTL2, restart handling, and the high-level wrapper for VTL return calls.

## Important APIs/Data Structures
- `hv_vtl_init_platform()` disables or replaces platform services that do not make sense in VTL firmware-like execution.
- `hv_vtl_early_init()` installs restart hooks, disables XSAVE usage, and replaces the AP wakeup callback.
- `hv_vtl_bringup_vcpu()` and `hv_vtl_wakeup_secondary_cpu()` construct the 64-bit VP context and issue `HVCALL_ENABLE_VP_VTL` plus `HVCALL_START_VP`.
- `mshv_vtl_return_call_init()` and `mshv_vtl_return_call()` coordinate the VTL return hypercall and FPU state save/restore.

## Control Flow
- Early init runs only for non-default VTLs discovered during Hyper-V bring-up.
- Platform init removes BIOS/legacy assumptions, disables unsupported real-mode and legacy device flows, and installs Hyper-V-specific reboot/time/NMI hooks.
- Secondary CPU bring-up translates APIC ID to VP index, collects GDT/IDT/TSS/LDT descriptors, fills a Hyper-V VP context with 64-bit control-register and segment state, then asks Hyper-V to enable and start that VP in the management VTL.
- VTL return calls save selected state in the VP assist page, restore guest FPU state, execute the assembly return-call shim, and save the resulting FPU state back.

## Dependencies
- Depends on Hyper-V hypercall infrastructure, VP assist pages, APIC hook replacement, and the assembly helper in `mshv_vtl_asm.S`.
- Pulls in some kernel-private x86 SMP/FPU headers because it is orchestrating CPU bring-up and register state directly.

## Integration Points
- Activated from `hyperv_init()` when `ms_hyperv.vtl > 0`.
- Hooks `machine_ops`, `x86_platform`, and APIC wakeup callbacks to make the rest of x86 boot operate in VTL mode.

## Risks
- XSAVE is explicitly unsupported here; booting without `noxsave` is treated as fatal.
- AP-start state is hand-built and architecture-sensitive, so descriptor/control-register mismatches can prevent secondary CPU bring-up.
- The code intentionally bypasses many legacy platform facilities, making assumptions about VTL firmware execution that must stay aligned with Hyper-V.

## Test/Build Signals
- Runtime logs print the detected VTL.
- Useful signals are successful secondary CPU bring-up in VTL mode, correct reboot behavior via triple fault, and successful `mshv_vtl_return_call()` round trips.
