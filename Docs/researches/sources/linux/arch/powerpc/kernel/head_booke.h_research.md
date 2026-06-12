# Research: sources/linux/arch/powerpc/kernel/head_booke.h

## Purpose
This header is the Book-E exception-entry macro layer used by low-level assembly startup files. It factors common prolog/epilog logic for normal, critical, machine-check, debug, syscall, and storage-related exceptions so platform-specific heads can build consistent vector tables.

## Important APIs/data structures
- Core setup macros: `SET_IVOR`, `ALLOC_STACK_FRAME`, `THREAD_NORMSAVE`, `BOOKE_CLEAR_BTB`.
- Prolog builders: `NORMAL_EXCEPTION_PROLOG`, `COMMON_EXCEPTION_PROLOG_END`, `SYSCALL_ENTRY`, `EXC_LEVEL_EXCEPTION_PROLOG`.
- Priority-level stack helpers: `BOOKE_LOAD_EXC_LEVEL_STACK`, `MC_STACK_BASE`, `CRIT_STACK_BASE`, `DBG_STACK_BASE`.
- Vector declaration macros: `START_EXCEPTION`, `EXCEPTION`, `CRITICAL_EXCEPTION`, `MCHECK_EXCEPTION`.
- Specialized handlers/macros: `DEBUG_DEBUG_EXCEPTION`, `DEBUG_CRIT_EXCEPTION`, `DATA_STORAGE_EXCEPTION`, `INSTRUCTION_STORAGE_EXCEPTION`, `ALIGNMENT_EXCEPTION`, `PROGRAM_EXCEPTION`, `DECREMENTER_EXCEPTION`, `FP_UNAVAILABLE_EXCEPTION`, `GUEST_DOORBELL_EXCEPTION`.
- Register-save helpers: `SAVE_xSRR`, `SAVE_MMU_REGS`.

## Control flow
- Normal exception macros save scratch GPRs, SRR state, CR/LR/XER/CTR, decide user-vs-kernel origin, allocate the correct exception frame, and prepare `r3` as the `pt_regs` pointer for C handlers.
- Syscall entry macros create syscall frames, handle KVM Book-E HV guest cases, clear CR state appropriately, and jump to `transfer_to_syscall`.
- Critical/machine-check/debug macros use alternate SPRGs and dedicated exception stacks so nested high-priority exceptions can be handled even while a normal exception path is mid-prolog.
- Vector macros append the handler call and branch to the correct return path such as `interrupt_return`, `ret_from_crit_exc`, `ret_from_mcheck_exc`, or `ret_from_debug_exc`.
- Storage/program/alignment/decrementer helper macros capture the key fault registers and dispatch into the corresponding C handlers.

## Dependencies
- Requires assembly context and PowerPC register/frame layout from `asm/ptrace.h`, `asm/thread_info.h`, `asm/kvm_asm.h`, and `asm/kvm_booke_hv_asm.h`.
- Depends on externally defined labels and routines such as `interrupt_return`, `transfer_to_syscall`, `prepare_transfer_to_handler`, `do_page_fault`, `timer_interrupt`, `program_check_exception`, and KVM handlers.

## Integration points
- Included directly by Book-E startup heads such as `head_85xx.S`.
- Encodes the contract between early assembly vectors and C trap handlers through the stack-frame layout and `pt_regs` conventions.
- Integrates optional KVM HV guest/host interception using `DO_KVM` and guest-doorbell special handling.

## Risks
- These macros are reused widely; a small save/restore or register-allocation error would propagate to many exception vectors.
- Nested critical/debug paths are especially sensitive because they intentionally operate during partially saved normal exceptions.
- Feature-fixup and KVM branches create configuration-specific behavior that is hard to reason about from any one consumer file.

## Test/build signals
- Build-time coverage comes from all Book-E assembly sources that include this header.
- Runtime confidence comes from booting Book-E systems and exercising normal, critical, machine-check, syscall, page-fault, debug, and timer exceptions.
- There are no header-local tests; correctness is inferred from system stability and exception behavior.
