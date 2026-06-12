# Research: sources/linux/arch/powerpc/include/asm/kvm_booke_hv_asm.h

## Purpose
Provides the BookE HV assembly-side exception-routing macro for KVM. Its role is to ensure guest-originated exceptions are diverted into KVM handlers instead of falling through to normal host handlers.

## Important APIs/Data Structures
The main API is the assembler-only `DO_KVM intno srr1` macro. It depends on feature-fixup support and embeds a `CPU_FTR_EMB_HV` conditional section that checks guest state via `mtocrf`/`bf` before branching to `kvmppc_handler_<intno>_<srr1>`.

## Control Flow
Runtime control flow is entirely assembly-driven. On exception entry, the generated code checks whether the processor is in guest state; if so, it branches to the KVM-specific handler, otherwise execution continues with the normal host exception path.

## Dependencies
Dependencies are the BookE HV exception-save conventions, `asm/feature-fixups.h`, and the KVM handler symbol names that must exist for each exception vector/srr1 variant. It is only meaningful under `CONFIG_KVM_BOOKE_HV` and assembler inclusion.

## Integration Points
This header integrates with the early exception entry code for BookE HV systems. The broader KVM exit path assumes these branches occur before generic host handlers can clobber guest context.

## Risks
The key risk is mismatch between the documented expected register-save state and the real exception prologues. Because the macro runs at the earliest exception stage, a bug here tends to be unrecoverable and difficult to instrument.

## Test/Build Signals
Build signals come from assembling BookE HV exception code with and without embedded-hypervisor CPU feature support. Runtime validation should cover guest exceptions from normal, critical, machine-check, debug, and TLB paths.
