# Research: sources/linux/arch/s390/include/asm/nmi.h

## Purpose
Defines machine-check/NMI classification bits, extended-save-area geometry, and the allocation/entry interfaces used by s390 machine-check handling.

## Important APIs/data structures
Important items are the `MCCK_CODE_*` bit macros, `union mci`, `struct mcesa`, and the functions `nmi_alloc_mcesa_early()`, `nmi_alloc_mcesa()`, `nmi_free_mcesa()`, `s390_handle_mcck()`, and `s390_do_machine_check()`.

## Control flow
The header models a flow where machine-check code examines the machine-check interruption code, consults validity bits in `union mci`, allocates or locates an extended save area, preserves vector/guarded-storage state in `struct mcesa`, then enters higher-level machine-check handling.

## Dependencies
Depends on generic bit/type helpers and on the wider machine-check/ptrace include graph for `struct pt_regs`.

## Integration points
Closely tied to lowcore machine-check fields, KVM’s machine-check save logic, and any arch code that must preserve extended state across exigent or repressible machine checks.

## Risks
Machine-check handling is inherently high stakes and often nested. The valid-bit interpretation and save-area sizing must match hardware expectations, or diagnostic state can be lost exactly when the system most needs it.

## Test/build signals
Signals come from successful machine-check handling on affected hardware and from KVM/host interactions that preserve volatile info correctly. Ordinary test environments rarely cover this deeply, so review quality matters.
