# Research: sources/linux/arch/powerpc/kernel/kvm.c

## Purpose
Provides PowerPC guest-side KVM paravirtual patching that rewrites selected privileged instructions to use the KVM magic page instead of taking expensive hypervisor exits. The file is an early-boot guest optimization layer, not the host KVM implementation.

## Important APIs/Data Structures
The central state is `kvm_patching_worked`, the temporary code buffer `kvm_tmp..kvm_tmp_end`, and patch helpers such as `kvm_patch_ins_*`, `kvm_alloc`, and `kvm_check_ins`. Exported assembly templates from `kvm_emul.S` provide relocatable code chunks for `mtmsrd`, `mtmsr`, `wrtee`, `wrteei`, and `mtsrin` emulation. Hypercall-facing data uses the shared `struct kvm_vcpu_arch_shared` layout via negative-offset accesses into the magic page.

## Control Flow
`kvm_guest_init` runs at `postcore_initcall` time, checks `kvm_para_available()`, ePAPR paravirtual enablement, and the `KVM_FEATURE_MAGIC_PAGE` capability, then enables guest optimizations. `kvm_use_magic_page` maps the magic page on all CPUs, does a fault-in self-test, disables local interrupts, walks `_stext.._etext`, skips the emulation templates themselves, and calls `kvm_check_ins` on each instruction word. `kvm_check_ins` pattern-matches privileged loads, stores, and control-register instructions and either rewrites them into direct magic-page accesses or patches them into branches to synthesized trampoline code placed in the temporary buffer.

## Dependencies
Depends on generic KVM paravirt interfaces, ePAPR hypercalls, PowerPC opcode definitions, text patching, instruction-cache flushing, and linker symbols describing text ranges and template regions. The code is configuration-sensitive across `CONFIG_64BIT`, `CONFIG_BOOKE`, `CONFIG_PPC_BOOK3S_32`, `CONFIG_PPC_E500`, and PPC64 guest idle support.

## Integration Points
This file bridges guest kernel text to KVM’s shared-state ABI. It integrates with `kvm_emul.S` templates, the hypervisor magic page mapping hypercall, and low-level PowerPC privileged register usage such as MSR, SPRGs, SRR0/1, DAR/DSISR, MAS registers, and TLB synchronization. On Book3S 64-bit guests it also forces `powersave_nap = 1` to favor virtualized idle behavior.

## Risks
The most serious risk is self-modifying kernel text early in boot; a wrong match or wrong branch range calculation can corrupt core privileged instructions across the entire image. The code also assumes interrupts stay disabled while patching to avoid unsynchronized access to guest-visible SPR state. Template-buffer exhaustion or branch-distance overflow causes a degraded fallback path, but partial patching still creates difficult-to-debug behavior differences.

## Test/Build Signals
Build signals include guest/paravirt configuration and architecture feature guards around BookE, E500, and 32/64-bit code generation. Runtime confirmation is the `KVM: Live patching for a fast VM worked/failed` log line and successful access to the mapped magic page. Failures tend to show up as early boot warnings, missed optimization logs, or guest crashes around rewritten privileged instructions.
