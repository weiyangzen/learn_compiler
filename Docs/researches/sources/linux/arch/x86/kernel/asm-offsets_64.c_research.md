# Research: sources/linux/arch/x86/kernel/asm-offsets_64.c

## Purpose
This file contributes 64-bit-specific offsets to the x86 asm-offset generator. It covers paravirt patch templates, KVM steal-time state, 64-bit `pt_regs`, and saved CPU context fields needed by assembly code on x86_64.

## Important APIs/Data Structures
- `main()`: emits offset records and returns 0; it is used only during offset generation.
- Optional paravirt/debug entry constant `PV_IRQ_save_fl`.
- Optional KVM guest constant `KVM_STEAL_TIME_preempted`.
- Bulk `pt_regs_*` offsets for the 64-bit register-save layout.
- `saved_context_*` offsets for control registers and GDT descriptor state.

## Control Flow
The file is included by `asm-offsets.c` in non-`CONFIG_X86_32` builds. `main()` emits offsets conditionally based on config gates such as `CONFIG_PARAVIRT`, `CONFIG_DEBUG_ENTRY`, and `CONFIG_KVM_GUEST`, then emits the common 64-bit register/context offsets.

## Dependencies
- 64-bit architecture headers such as `<asm/ia32.h>` and optionally `<asm/kvm_para.h>`.
- kbuild offset macros provided by the including compilation unit.

## Integration Points
- Feeds x86_64 entry/paravirt assembly, KVM guest assembly helpers, and context save/restore code.
- Serves only as a subordinate generator included from `asm-offsets.c`.

## Risks
- Wrong offsets here would directly corrupt 64-bit entry/exit and virtualization-related assembly paths.
- Conditional emission means missing config coverage can hide problems until a specific build flavor is exercised.

## Test/Build Signals
- Successful asm-offset generation in 64-bit builds is the immediate build signal.
- Runtime validation is indirect: correct interrupt/exception entry, paravirt patching, and KVM guest behavior.
