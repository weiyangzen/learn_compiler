# Research: sources/linux/arch/arm64/include/asm/kvm_asm.h

## Purpose
Defines the shared host-to-hypervisor ABI for arm64 KVM assembly and C code: exception encodings, SMCCC function numbering, VHE/nVHE symbol-selection helpers, EL2 utility macros, and the host-visible hypercall symbol list.

## Important APIs/Data Structures
Key interfaces are the `ARM_EXCEPTION_*` constants and decoders, the `enum __kvm_host_smccc_func` hypercall numbers, `DECLARE_KVM_*_SYM` and `CHOOSE_*_SYM` symbol-selection macros, `per_cpu_ptr_nvhe_sym()`, `struct kvm_nvhe_init_params`, `struct kvm_nvhe_stacktrace_info`, `kvm_ksym_ref()`, the `__kvm_at()` macro, and exported EL2 entry points such as `__kvm_vcpu_run`, `__kvm_adjust_pc`, and TLB flush helpers.

## Control Flow
The file first establishes exception and SMCCC numbering, then uses compile-time mode checks to decide whether callers should resolve VHE or nVHE symbols, or choose dynamically at boot in the host kernel. It also wraps faultable AT instructions with an exception-table based recovery path, and exposes EL2 panic/trap entry points for host-side diagnostics.

## Dependencies
Depends on `asm/hyp_image.h`, `asm/insn.h`, `asm/virt.h`, `asm/sysreg.h`, per-CPU infrastructure, and the KVM split-hypervisor build model. It also relies on SMCCC numbering conventions and Linux exception-table machinery.

## Integration Points
This is a central integration header for all arm64 KVM host/hyp boundary code. Host C code, nVHE/VHE EL2 code, TLB and timer helpers, tracing hooks, and protected KVM all use its symbol indirection and hypercall numbering.

## Risks
Symbol-selection mistakes can make host code call the wrong EL2 image or access an invalid per-CPU region. The SMCCC numbering must remain stable across host and hypervisor builds, and the fault-recovery assembly in `__kvm_at()` is fragile because it runs in EL2 state with manual SPSR/ELR repair.

## Test/Build Signals
Signals include successful VHE and nVHE builds, clean KVM initialization via the declared SMCCC IDs, working vCPU runs and TLB maintenance hypercalls, and usable hyp panic backtraces in non-protected mode.
