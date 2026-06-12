# Research: sources/linux/arch/x86/kvm/Makefile

## Purpose
This file defines how the x86 KVM backend is built: compile flags, object composition for common/core and vendor backends, generated assembly-offset headers, and a build-time export-policy check.

## Important APIs/data structures
- `ccflags-y += -I $(srctree)/arch/x86/kvm` and `ccflags-$(CONFIG_KVM_WERROR) += -Werror`: directory-local compile policy.
- Object aggregates: `kvm-y`, `kvm-intel-y`, `kvm-amd-y`, plus feature-dependent additions for IOAPIC, Hyper-V, Xen, SMM, SGX, TDX, SEV, and Hyper-V host integration.
- Module targets: `obj-$(CONFIG_KVM_X86) += kvm.o`, `obj-$(CONFIG_KVM_INTEL) += kvm-intel.o`, `obj-$(CONFIG_KVM_AMD) += kvm-amd.o`.
- Generated header rule: `kvm-asm-offsets.h` from `kvm-asm-offsets.s`.
- Export-policy macros `get_kvm_exports` and `check_kvm_exports`.

## Control flow
- The Makefile starts by adding include paths and optional `-Werror`, then includes `virt/kvm/Makefile.kvm` for generic KVM rules.
- It builds the common x86 KVM object list, then appends vendor- and feature-specific object files according to Kconfig symbols.
- Special assembly objects for VM entry (`svm/vmenter.o`, `vmx/vmenter.o`) depend on the generated `kvm-asm-offsets.h`.
- When `CONFIG_KVM_X86` is enabled, the bottom section recursively greps x86 and generic KVM sources for forbidden `EXPORT_SYMBOL_GPL` or `EXPORT_SYMBOL` usage, filters a small allowlist, and turns violations into build errors.

## Dependencies
- Kconfig symbols from `arch/x86/kvm/Kconfig` and generic rules from `virt/kvm/Makefile.kvm`.
- Standard kernel build macros such as `filechk`, `targets`, `clean-files`, and recursive `grep`/`wc` shell evaluation.

## Integration points
- This file is the concrete build counterpart to `Kconfig`, mapping configuration choices to compiled object sets.
- The generated `kvm-asm-offsets.h` feeds assembly sources in both Intel VMX and AMD SVM paths.
- The export-policy check enforces an architectural boundary between internal KVM symbols and externally consumable interfaces across `arch/x86/kvm` and `virt/kvm`.

## Risks
- The object lists are authoritative; omissions or mis-gated files would silently drop backend functionality.
- The shell-based export checker can fail builds based on textual matches, so the allowlist must stay aligned with intentional external exports.
- Hyper-V host conditional blocks add extra objects outside the normal guest-feature toggles, increasing config interaction complexity.

## Test/build signals
- Build output directly reflects this file through which objects are compiled into `kvm.o`, `kvm-intel.o`, and `kvm-amd.o`.
- The export checker provides explicit build-time failures with offending file/line listings when symbol-export policy is violated.
- `clean-files += kvm-asm-offsets.h` and generated-header dependencies are concrete signals for incremental-build behavior.
