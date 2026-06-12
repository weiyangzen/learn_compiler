# Research: sources/linux/arch/powerpc/include/asm/dbell.h

## Purpose
Defines PowerPC doorbell/message-send encodings and inline helpers for local/core/global IPI delivery using `msgsnd`-style instructions.

## Important APIs/data structures
Important items are `enum ppc_dbell`, message encoding macros such as `PPC_DBELL_TYPE()`, `_ppc_msgsnd()`, `ppc_msgsync()`, `_ppc_msgclr()`, `ppc_msgsnd_sync()`, `ppc_msgsnd()`, and the SMP helpers `doorbell_global_ipi()`, `doorbell_core_ipi()`, and `doorbell_try_core_ipi()`.

## Control flow
The implementation picks Book3S vs non-Book3S instruction sequences at build time and chooses HV-aware alternatives with feature-fixup inline assembly. IPI helpers compute a tag from PIR or thread-in-core index, order prior stores with `sync`, notify KVM via `kvmppc_set_host_ipi()`, and then send the message.

## Dependencies
Depends on `linux/smp.h`, `linux/threads.h`, `asm/cputhreads.h`, `asm/ppc-opcode.h`, `asm/feature-fixups.h`, and `asm/kvm_ppc.h`.

## Integration points
Used by SMP interrupt delivery and platform code that targets CPUs through doorbell facilities rather than generic interrupt controllers.

## Risks
Correctness depends on CPU feature availability (`CPU_FTR_DBELL`, HV mode, core topology) and on choosing the right tag namespace. Sending a core doorbell to a non-sibling CPU is explicitly guarded but still a potential misuse point.

## Test/build signals
Build signals include assembly of the fixup-embedded inline helpers. Runtime confidence comes from SMP IPI delivery, KVM host-IPI interaction, and doorbell exception handling.
