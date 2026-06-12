# Research: sources/linux/arch/x86/kvm/vmx/x86_ops.h

## Purpose
`x86_ops.h` is the VMX backend's outward-facing operations header for the x86 KVM core. It declares the VMX implementation of hardware setup, VM and vCPU lifecycle hooks, guest run and exit handling, register and control manipulation, interrupt injection, MMU/TLB maintenance, timer support, and optional TDX-specific alternatives. In practice, it is the declaration layer that lets generic x86 KVM code bind to Intel VMX behavior through function tables and direct backend calls.

## Important APIs/Data Structures
The most important exported objects are `vt_x86_ops` and `vt_init_ops`, both declared as `__initdata`. They represent the VMX-provided operation tables that generic KVM x86 code uses during backend registration and initialization.

Lifecycle APIs include `vmx_hardware_setup()`, `vmx_hardware_unsetup()`, `vmx_check_processor_compat()`, `vmx_enable_virtualization_cpu()`, `vmx_disable_virtualization_cpu()`, `vmx_vm_init()`, `vmx_vm_destroy()`, `vmx_vcpu_precreate()`, `vmx_vcpu_create()`, `vmx_vcpu_load()`, `vmx_vcpu_put()`, `vmx_vcpu_free()`, and `vmx_vcpu_reset()`.

Guest execution APIs include `vmx_vcpu_pre_run()`, `vmx_vcpu_run()`, `vmx_handle_exit()`, and `vmx_handle_exit_irqoff()`. Instruction emulation and intercept decisions are represented by `vmx_skip_emulated_instruction()`, `vmx_update_emulated_instruction()`, `vmx_check_emulate_instruction()`, and `vmx_check_intercept()`.

Register, segment, and control-state APIs include `vmx_set_msr()`, `vmx_get_msr()`, `vmx_get_segment()`, `vmx_set_segment()`, `vmx_get_cpl()`, `vmx_is_valid_cr0()`, `vmx_set_cr0()`, `vmx_load_mmu_pgd()`, `vmx_set_cr4()`, `vmx_is_valid_cr4()`, `vmx_set_efer()`, `vmx_get_idt()`, `vmx_set_idt()`, `vmx_get_gdt()`, `vmx_set_gdt()`, `vmx_set_dr7()`, `vmx_sync_dirty_debug_regs()`, `vmx_cache_reg()`, `vmx_get_rflags()`, and `vmx_set_rflags()`.

Interrupt and APIC virtualization hooks include `vmx_apic_init_signal_blocked()`, `vmx_set_virtual_apic_mode()`, `vmx_hwapic_isr_update()`, `vmx_sync_pir_to_irr()`, `vmx_deliver_interrupt()`, `vmx_inject_irq()`, `vmx_inject_nmi()`, `vmx_inject_exception()`, `vmx_cancel_injection()`, `vmx_interrupt_allowed()`, `vmx_nmi_allowed()`, `vmx_get_nmi_mask()`, `vmx_set_nmi_mask()`, `vmx_enable_nmi_window()`, `vmx_enable_irq_window()`, `vmx_update_cr8_intercept()`, `vmx_set_apic_access_page_addr()`, `vmx_refresh_apicv_exec_ctrl()`, and `vmx_load_eoi_exitmap()`.

MMU and timing hooks include `vmx_flush_tlb_all()`, `vmx_flush_tlb_current()`, `vmx_flush_tlb_gva()`, `vmx_flush_tlb_guest()`, `vmx_get_mt_mask()`, `vmx_get_l2_tsc_offset()`, `vmx_get_l2_tsc_multiplier()`, `vmx_write_tsc_offset()`, `vmx_write_tsc_multiplier()`, `vmx_update_cpu_dirty_logging()`, `vmx_set_hv_timer()`, and `vmx_cancel_hv_timer()`.

The optional `CONFIG_KVM_INTEL_TDX` section declares a parallel set of TDX-specific hooks for VM init, vCPU lifecycle, run, exit handling, interrupt delivery, MSR access, IOCTLs, and TLB/MMU operations.

## Control Flow
As a declaration header, `x86_ops.h` encodes the high-level VMX control flow by naming the phases and transitions that the generic x86 KVM core can invoke.

Initialization flow begins with hardware-wide setup (`vmx_hardware_setup()`), CPU compatibility checks, and per-CPU virtualization enablement. VM creation then moves through `vmx_vm_init()` and `vmx_vcpu_precreate()/vmx_vcpu_create()`. Execution flow for each entry to the guest is represented by `vmx_vcpu_pre_run()`, `vmx_vcpu_run()`, and `vmx_handle_exit()`, with `vmx_handle_exit_irqoff()` handling the subset of exit work that must occur before interrupts are re-enabled.

State-management flow is split across targeted hooks. Generic KVM can ask the backend to validate or write CR0/CR4/EFER, fetch or install descriptor tables and segments, update instruction-emulation bookkeeping, patch hypercalls, inject events, or refresh APIC virtualization control state. TLB and MMU-related changes flow through the flush and page-root loaders, while nested timing and dirty-logging changes flow through the TSC and dirty-log helpers.

The TDX declarations show an alternate control-flow lane for confidential guests. The presence of parallel functions like `tdx_vcpu_run()` and `tdx_handle_exit()` indicates that the broader VT backend dispatches between standard VMX and TDX-specific implementations depending on guest type.

## Dependencies
The header depends on `<linux/kvm_host.h>` for core KVM types and on `x86.h` for x86 KVM operation-table definitions and related types such as `fastpath_t`, `struct x86_instruction_info`, `enum x86_intercept_stage`, and `struct x86_exception`.

Conditional sections depend on `CONFIG_KVM_SMM`, `CONFIG_X86_64`, and `CONFIG_KVM_INTEL_TDX`, which alter which lifecycle, timer, and confidential-computing hooks are visible to the rest of the build.

## Integration Points
This header is the main declaration bridge between the VMX implementation and the generic x86 KVM subsystem. The exported `vt_x86_ops` and `vt_init_ops` tables integrate directly with KVM's backend registration path, while the function declarations provide the concrete entry points those tables and adjacent VMX code reference.

It also integrates multiple VMX subdomains into the common x86 KVM lifecycle: APIC virtualization, event injection, instruction emulation, MSR emulation, MMU/TLB handling, Hyper-V timer support, and nested timing state. The TDX section integrates the confidential-VM extension into the same outward-facing surface so that higher layers can switch implementations without redefining the contract.

## Risks
Because this file is an interface definition, its main risks are contract drift and dispatch ambiguity. If implementations elsewhere stop matching these declarations semantically, the generic KVM x86 core can call functions in the wrong phase or with assumptions that no longer hold.

The breadth of the interface also signals high coupling. Changes in interrupt delivery, MMU behavior, timer semantics, or MSR handling ripple through this contract. The parallel TDX function set adds another maintenance burden because standard VMX and TDX behavior must remain coherent where the x86 core expects equivalent semantics.

Configuration guards are another risk area. Missing or inconsistent implementations for `CONFIG_KVM_SMM`, `CONFIG_X86_64`, or `CONFIG_KVM_INTEL_TDX` paths would appear as build or link failures, but semantic mismatches could still survive compilation.

## Test/Build Signals
The main build signal is successful compilation and linkage of the VMX backend against the x86 KVM core with the declared prototypes and operation tables. Because this file is almost entirely declarations, interface breakage is most likely to surface as prototype mismatches, missing definitions, or configuration-specific link failures.

Runtime validation depends on exercising the lifecycle phases the header exposes: hardware enablement, VM/vCPU creation, guest entry/exit, event injection, MMU invalidation, APIC virtualization, and optional TDX paths. In other words, the header itself emits no warnings or assertions, but its quality is reflected by whether the broader VMX backend can register and execute all of the declared hooks correctly.
