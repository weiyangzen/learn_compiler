# Research: sources/linux/arch/powerpc/kvm/booke_interrupts.S

## Purpose
This assembly file implements the low-level guest/host transition path for BookE PR-mode KVM. It provides exception stubs that capture guest state, redirect control into `kvmppc_handle_exit()`, and restore either host or guest context. It also exports helper entry points for copying the guest SPE state.

## Important APIs/data structures
- Macros `__KVM_HANDLER`, `KVM_HANDLER`, and `KVM_DBG_HANDLER` generate vector-specific exception stubs.
- `NEED_INST_MASK`, `NEED_DEAR_MASK`, and `NEED_ESR_MASK` control which exits require extra state capture before host code can clobber registers.
- Global symbols `kvmppc_handlers_start`, `kvmppc_handlers_end`, and `kvmppc_booke_handler_addr` are consumed by `booke.c` and `e500.c` to build the hijacked exception page.
- `kvmppc_resume_host` is the central host-side exit trampoline.
- `__kvmppc_vcpu_run` is the guest entry routine invoked from C.
- `kvmppc_save_guest_spe` and `kvmppc_load_guest_spe` save/restore SPE vector state when enabled.

## Control flow
- A guest exception enters one of the generated `kvmppc_handler_*` stubs.
- The stub saves enough guest GPR/CTR/PC state into the `struct kvm_vcpu` backing area and branches to `kvmppc_resume_host`.
- `kvmppc_resume_host` conditionally copies the faulting instruction, DEAR, and ESR, saves the remaining guest volatile state, restores host PID/IVPR/stack context, and calls `kvmppc_handle_exit()`.
- Depending on the return flags, it either performs a heavyweight return to the host C caller or a lightweight re-entry to the guest.
- `__kvmppc_vcpu_run` performs the reverse transition: save host non-volatiles, install guest non-volatiles, switch shadow PID and IVPR, reload guest SPRG state, set SRR0/SRR1 from saved guest state, and execute `rfi`.

## Dependencies
- Depends on KVM assembly offsets and layout macros from `asm/kvm_asm.h` and `asm/asm-offsets.h`.
- Assumes the `struct kvm_vcpu` layout used by the generated `VCPU_*` offsets.
- Closely tied to C-side exit semantics in `kvmppc_handle_exit()` and initialization code that copies handler bodies to the current IVOR offsets.
- Optional SPE helpers depend on `CONFIG_SPE`.

## Integration points
- `booke.c` allocates the exception page and copies handler bodies referenced by `kvmppc_booke_handler_addr`.
- Guest entry in `booke.c:kvmppc_vcpu_run()` ultimately calls `__kvmppc_vcpu_run`.
- Exit handling continues in `booke.c:kvmppc_handle_exit()`.
- e500 module init extends the handler table by copying additional exception stubs beyond the generic first 16 entries.

## Risks
- This code depends on exact stack and `struct kvm_vcpu` offset layouts; even small structural drift can cause silent state corruption.
- The comments explicitly note a dangerous window around IVPR switching and debug clearing; faults or breakpoints in the wrong place can misattribute host/guest events.
- Debug-interrupt handling is split between guest-originated and host-transition-originated cases, making correctness sensitive to SRR/CSRR contents and MSR bits.

## Test/build signals
- Build signals come from architecture assembly successfully assembling against current offset headers.
- Runtime signals include correct guest re-entry, correct capture of faulting instruction/DEAR/ESR for the relevant exception classes, and correct handling of lightweight vs heavyweight exits.
- SPE-enabled builds add another validation surface through `kvmppc_save_guest_spe`/`kvmppc_load_guest_spe`.
