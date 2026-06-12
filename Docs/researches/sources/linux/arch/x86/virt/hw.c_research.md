# Research: sources/linux/arch/x86/virt/hw.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/virt/hw.c`.

## Important APIs/Data Structures
- Key local symbols: x86_virt_register_emergency_callback, x86_virt_unregister_emergency_callback, x86_virt_invoke_kvm_emergency_callback, x86_virt_cpu_vmxon, _ASM_EXTABLE, x86_vmx_enable_virtualization_cpu, x86_vmx_disable_virtualization_cpu, x86_vmx_emergency_disable_virtualization_cpu, x86_vmx_exit, for_each_possible_cpu
- Exposed or relied-on interfaces are informed by includes such as: linux/cpu.h, linux/cpumask.h, linux/errno.h, linux/kvm_types.h, linux/list.h, linux/percpu.h, asm/perf_event.h, asm/processor.h

## Control Flow
- Primary callable units include: x86_virt_register_emergency_callback, x86_virt_unregister_emergency_callback, x86_virt_invoke_kvm_emergency_callback, x86_virt_cpu_vmxon, _ASM_EXTABLE, x86_vmx_enable_virtualization_cpu, x86_vmx_disable_virtualization_cpu, x86_vmx_emergency_disable_virtualization_cpu
- Functions generally validate inputs or machine state and then return translated status/results.

## Dependencies
- Direct includes: linux/cpu.h, linux/cpumask.h, linux/errno.h, linux/kvm_types.h, linux/list.h, linux/percpu.h, asm/perf_event.h, asm/processor.h

## Integration Points
- Integrates with x86 virtualization support for KVM, SEV/SNP, or TDX-related control paths.
- Notable local entry points or exported helpers include: x86_virt_register_emergency_callback, x86_virt_unregister_emergency_callback, x86_virt_invoke_kvm_emergency_callback, x86_virt_cpu_vmxon, _ASM_EXTABLE, x86_vmx_enable_virtualization_cpu

## Risks
- Virtualization or memory-encryption paths are sensitive to firmware state, CPU feature gating, and platform-specific error handling.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_KVM_AMD, CONFIG_KVM_INTEL
