# Research: sources/linux/arch/x86/kernel/cpu/feat_ctl.c

## Purpose
This file owns early initialization of `MSR_IA32_FEAT_CTL` on x86 CPUs, mainly to decide whether VMX and SGX are usable and to expose the resulting capabilities through `cpuinfo_x86` feature bits. When `CONFIG_X86_VMX_FEATURE_NAMES` is enabled, it also translates multiple VMX capability MSRs into the synthetic `vmx_capability[]` words and legacy `/proc/cpuinfo` flags.

## Important APIs/data structures
- `init_ia32_feat_ctl(struct cpuinfo_x86 *c)`: main entry point for FEAT_CTL probing, locking, and capability pruning.
- `init_vmx_capabilities(struct cpuinfo_x86 *c)`: reads VMX MSRs and populates `c->vmx_capability[]`.
- `struct cpuinfo_x86`: receives `X86_FEATURE_*` capability mutations and VMX capability words.
- Early param `nosgx`: clears `X86_FEATURE_SGX` globally before normal CPU init.
- MSR helpers: `rdmsrq_safe()`, `wrmsrq()`, `rdmsr_safe()`, `rdmsr()`.

## Control flow
`nosgx` can disable SGX before CPU feature setup. `init_ia32_feat_ctl()` then reads `MSR_IA32_FEAT_CTL`; if the MSR is inaccessible it clears VMX and SGX and returns. It derives whether the kernel intends to use VMX (`CONFIG_KVM_INTEL`) and SGX (`CONFIG_X86_SGX`, `CONFIG_X86_SGX_KVM`), programs the FEAT_CTL MSR only if BIOS left it unlocked, then marks `X86_FEATURE_MSR_IA32_FEAT_CTL`.

The function next validates whether BIOS actually enabled VMX inside/outside SMX as required by `tboot`, and if not, removes `X86_FEATURE_VMX`. If VMX survives and VMX feature naming is enabled, `init_vmx_capabilities()` reads the processor, secondary, tertiary, pin-based, VMFUNC, and EPT/VPID MSRs and folds them into synthetic feature words plus compatibility CPUID flags like `X86_FEATURE_EPT`, `X86_FEATURE_VPID`, and `X86_FEATURE_TPR_SHADOW`.

The SGX path runs afterward. It checks FEAT_CTL SGX enable bits, disables SGX if BIOS blocked it, disables SGX virtualization when VMX is unavailable, and downgrades or disables launch control depending on whether KVM-only SGX virtualization remains viable.

## Dependencies
- Kernel config gates: `CONFIG_KVM_INTEL`, `CONFIG_X86_SGX`, `CONFIG_X86_SGX_KVM`, `CONFIG_X86_VMX_FEATURE_NAMES`.
- Trusted boot state from `tboot_enabled()`.
- MSR constants in `asm/msr-index.h` and VMX feature constants in `asm/vmx.h`.
- CPU capability helpers from `asm/cpufeature.h`.

## Integration points
- Called from Intel CPU initialization paths after CPUID enumeration and before higher-level virtualization or SGX subsystems rely on feature bits.
- Its `cpuinfo_x86` mutations affect KVM enablement, SGX driver bring-up, and user-visible CPU flags.
- Error messages guide operators when BIOS locked out VMX or SGX.

## Risks
- Incorrect FEAT_CTL programming can permanently lock out VMX/SGX for the boot until reset because the MSR is lockable.
- Capability synthesis is sensitive to MSR layout assumptions; bad decoding would misreport virtualization features to KVM and userspace.
- SGX behavior depends on a nuanced split between driver support and KVM virtualization support; regressions here can silently over-advertise or under-advertise SGX.

## Test/build signals
- Build signals: compile-time dependency on VMX feature naming option and SGX/KVM configs.
- Runtime signals: one-time logs for BIOS-disabled VMX, SGX, or locked SGX launch control; `/proc/cpuinfo` flags and KVM/SGX bring-up behavior validate the result.
