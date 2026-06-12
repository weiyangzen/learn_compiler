# Research: sources/linux/arch/x86/kvm/svm/vmenter.S

## Purpose
`vmenter.S` contains the assembly trampolines that actually transition a KVM SVM vCPU into guest mode and back. It is responsible for register save/restore, `VMLOAD`/`VMSAVE`/`VMRUN` sequencing, SPEC_CTRL switching, return-stack-buffer and RETBleed mitigations, per-CPU host-state restoration, and a separate guest-entry path for SEV-ES vCPUs.

## Important APIs and data structures
- `__svm_vcpu_run`: the standard SVM guest-entry function called from `svm_vcpu_enter_exit()` in `svm.c`.
- `__svm_sev_es_vcpu_run`: the SEV-ES variant that relies on a host save area rather than manually shuttling guest GPRs through the VMCB-backed generic register array.
- Offset macros such as `VCPU_RCX`, `VCPU_RDX`, `VCPU_RBX`, and `SVM_vmcb01_pa`: these are generated from C structure layouts and define how the assembly code reaches `struct vcpu_svm` fields and generic vCPU register storage.
- Macros `RESTORE_GUEST_SPEC_CTRL` / `_BODY` and `RESTORE_HOST_SPEC_CTRL` / `_BODY`: out-of-line sequences that switch `MSR_IA32_SPEC_CTRL` only when the guest and host values differ, minimizing overhead while preserving speculation safety.
- `SVM_CLEAR_CPU_BUFFERS`, `FILL_RETURN_BUFFER`, and `UNTRAIN_RET_VM`: mitigation hooks for microarchitectural attacks around VM entry/exit.

## Control flow
- `__svm_vcpu_run` saves callee-saved host registers, preserves `spec_ctrl_intercepted`, the host save-area physical address, and the `svm` pointer on the stack, then normalizes `svm` into `%rdi`/`%edi`.
- It optionally restores the guest SPEC_CTRL MSR, `VMLOAD`s host-switchable state from `vmcb01`, loads the active VMCB physical address from `current_vmcb`, restores guest GPRs from `vcpu->arch.regs`, clears CPU buffers if needed, and executes `VMRUN`.
- After VMEXIT it pops `svm`, saves guest GPRs back into `vcpu->arch.regs`, performs `VMSAVE` on `vmcb01`, `VMLOAD`s the host save area to regain per-CPU state such as GSBASE, stuffs the RSB, restores the host SPEC_CTRL state, untrains return prediction, zeros guest-derived registers to reduce speculative use, restores saved host registers, and returns to C.
- Exception-table fixups around `VMLOAD`, `VMRUN`, and `VMSAVE` redirect faults to retry-or-`ud2` sequences that treat `virt_rebooting` specially.
- `__svm_sev_es_vcpu_run` follows a similar high-level pattern but saves host non-volatile registers into the SEV-ES host save area, does not manually shuttle guest GPRs through the generic register array, and uses a simpler frame-based return path.

## Dependencies
- Architecture asm infrastructure from `linux/linkage.h`, `asm/asm.h`, `asm/frame.h`, `asm/nospec-branch.h`, and KVM-specific offset headers such as `kvm-asm-offsets.h`.
- Offset constants generated from C structures in `svm.h` and generic KVM x86 data structures.
- C helpers and calling conventions assumed by `svm.c`, particularly the `__svm_vcpu_run(svm, spec_ctrl_intercepted)` and `__svm_sev_es_vcpu_run(svm, spec_ctrl_intercepted, hostsa)` call sites.
- CPU feature alternatives (`ALTERNATIVE`, `ALTERNATIVE_2`) for mitigating behavior based on `X86_FEATURE_MSR_SPEC_CTRL`, `X86_FEATURE_V_SPEC_CTRL`, `X86_FEATURE_CLEAR_CPU_BUF_VM`, and `X86_FEATURE_RSB_VMEXIT`.

## Integration points
- `svm_vcpu_enter_exit()` in `svm.c` is the direct caller and wraps these trampolines with IRQ-state transitions and guest-state enter/exit annotations.
- The file relies on `struct vcpu_svm` layout stability; offset mismatches would corrupt guest or host register state immediately.
- SPEC_CTRL handling integrates with `svm.c`’s decision about whether `MSR_IA32_SPEC_CTRL` writes were intercepted in the guest.
- SEV-ES integration depends on the host save area returned by `sev_es_host_save_area()` and on the SEV-ES control flow in the SVM C code.

## Risks
- This is one of the backend’s highest-risk files because tiny ordering mistakes can corrupt host state, leak guest state, or break mitigations. The comments explicitly constrain control flow around the SPEC_CTRL sequences to avoid unsafe returns or indirect branches.
- The code is highly sensitive to generated offsets and calling convention details across 32-bit and 64-bit builds.
- Fault fixup behavior depends on `virt_rebooting`; unexpected faults outside that context become `ud2`, which is appropriate for catching severe invariants but can produce hard failures.
- The assembly path must stay aligned with C-side assumptions about which registers live in the VMCB versus `vcpu->arch.regs`, especially for standard SVM versus SEV-ES guests.

## Test/build signals
- Build-time signals are strong: this file depends on generated offset headers and architecture alternative-patching macros, so many structural inconsistencies fail at compile or link time.
- Runtime signals are indirect but immediate: every SVM guest entry/exit traverses this code, so regressions usually surface as guest-entry failures, crashes, or incorrect speculation-control behavior.
- The extable/fixup blocks and `virt_rebooting` checks are explicit failure-handling signals for low-level instruction faults during VM entry/exit.
