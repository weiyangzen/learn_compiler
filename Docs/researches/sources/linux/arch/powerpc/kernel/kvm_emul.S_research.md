# Research: sources/linux/arch/powerpc/kernel/kvm_emul.S

## Purpose
Supplies the relocatable PowerPC assembly templates that `kvm.c` copies into a scratch code area when replacing expensive privileged guest instructions. The templates emulate selected MSR and SPR operations by updating the KVM magic page in memory and only falling back to the original instruction when the change is architecturally critical.

## Important APIs/Data Structures
Important symbols are `kvm_template_start`, `kvm_template_end`, and the individual templates `kvm_emulate_mtmsrd`, `kvm_emulate_mtmsr`, `kvm_emulate_wrtee`, `kvm_emulate_wrteei_0`, and `kvm_emulate_mtsrin`. Each template exports offset and length metadata such as `*_branch_offs`, `*_reg_offs`, `*_orig_ins_offs`, and `*_len`, which let C code patch register operands, embed the original instruction, and branch back to the caller. The `SCRATCH_SAVE` and `SCRATCH_RESTORE` macros use scratch fields in the shared KVM magic page to preserve state across the emulation sequence.

## Control Flow
Every template begins by marking a critical section and spilling scratch state into the shared page. The body loads or updates the emulated register state in memory, checks whether a pending interrupt or critical MSR bit transition requires a true privileged instruction, and either falls through to an in-memory state update or restores scratch state and executes the original instruction. Each path ends by branching back to the patched caller through a relocation slot that `kvm.c` fills in.

## Dependencies
This file depends on PowerPC assembler helpers, register definitions, page constants, KVM magic-page offsets from `asm/kvm_asm.h`, and 32/64-bit compatibility macros. The templates are tightly coupled to the exact shared-memory layout expected by KVM guests and hosts.

## Integration Points
The integration contract is explicit: `kvm.c` copies these templates byte-for-byte, patches operand slots, records template lengths, and branches kernel instructions into them. The templates interact with hypervisor-shared fields such as guest MSR state, interrupt-pending state, scratch registers, and critical-section markers.

## Risks
These snippets execute in privileged kernel context after runtime patching, so any offset mismatch between the C code and assembly metadata is catastrophic. Because they intentionally avoid true privileged instructions in some cases, the correctness boundary is subtle: a wrong interrupt check or wrong safe-bit mask can keep the guest running with stale interrupt semantics or inconsistent MSR state.

## Test/Build Signals
Build-time signals are the BookE- and 32/64-bit-gated template variants. Runtime evidence comes indirectly through successful KVM magic-page patching and correct guest handling of `mtmsr(d)`, `wrtee(i)`, and `mtsrin` without excessive exits. Regressions typically surface as broken interrupt delivery, incorrect guest SR/SPR state, or crashes shortly after boot in virtualized guests.
