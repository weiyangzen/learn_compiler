# Research: sources/linux/arch/powerpc/include/asm/book3s/64/kup.h

## Purpose
Implements Book3S 64-bit KUAP/KUEP and pkey save/restore helpers using AMR and IAMR. It provides both assembly macros for exception entry/exit and C helpers for current-thread access-state management.

## Important APIs/Data Structures
Important macros are `AMR_KUAP_BLOCK_READ`, `AMR_KUAP_BLOCK_WRITE`, `AMR_KUEP_BLOCKED`, `AMR_KUAP_BLOCKED`, and assembler helpers like `kuap_user_restore`, `kuap_kernel_restore`, `kuap_check_amr`, and `kuap_save_amr_and_lock`. In C, important APIs include `current_thread_amr()`, `current_thread_iamr()`, `kuap_user_restore()`, and the static key `uaccess_flush_key`.

## Control Flow
Entry paths save AMR/IAMR into the stack frame, optionally replace them with blocked values, and distinguish kernel-vs-user return paths. Restore paths compare current and saved values to avoid unnecessary `mtspr`, while C helpers derive default values for kernel threads and gate all work on MMU feature bits such as PKEY, KUAP, and KUEP.

## Dependencies
Depends on Book3S 64-bit register definitions, MMU feature patching macros, `pt_regs`, jump labels, scheduler state, and optional `CONFIG_PPC_PKEY`/`CONFIG_PPC_KUAP`/`CONFIG_PPC_KUAP_DEBUG` support.

## Integration Points
Integrated deeply into exception entry/exit assembly, user access bracketing, and pkey-aware execution protection on PPC64 Book3S systems. It is one of the main enforcement layers for kernel/user isolation.

## Risks
AMR/IAMR state transitions are security-sensitive: a missed restore or incorrect blocked value can open user memory or executable access unexpectedly. The combined assembly/C split and heavy feature patching make the code difficult to reason about without full-path review.

## Test/Build Signals
Build signals are successful assembly and C compilation under the different pkey/KUAP/KUEP configs. Runtime signals are correct usercopy and execution-protection behavior, plus debug WARNs when enabled.
