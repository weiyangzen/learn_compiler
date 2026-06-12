# Research: sources/linux/arch/arm64/kvm/hyp/exception.c

## Purpose
This file implements architectural exception injection and PC adjustment for guests after hyp-side emulation. It translates pending KVM exception flags into guest-visible EL1 or virtual EL2 exception entry state for both AArch64 and AArch32 guests.

## Important APIs/Data Structures
- Internal helpers include `enter_exception64()`, `get_except32_cpsr()`, `enter_exception32()`, and `kvm_inject_exception()`.
- Public hyp entry point is `__kvm_adjust_pc()`.
- It manipulates vCPU context fields such as PC, CPSR/PSTATE, ELR/SPSR, and AArch32 banked SPSRs.

## Control Flow
- `__kvm_adjust_pc()` checks whether hyp emulation left `PENDING_EXCEPTION` or only `INCREMENT_PC`.
- If an exception is pending, `kvm_inject_exception()` selects the appropriate AArch32 or AArch64 entry path based on guest mode and queued exception flags.
- `enter_exception64()` computes vector offset from current and target EL, writes ELR/SPSR, and synthesizes the new PSTATE according to architected exception-entry rules.
- `enter_exception32()` computes the return LR offset, stores the proper banked SPSR and LR for ABT or UND mode, and branches to either high vectors or `VBAR_EL1`.

## Dependencies
- Uses `hyp/adjust_pc.h`, nested helpers, KVM sysreg accessors, and MTE feature checks.
- Behavior differs for VHE versus nVHE through helper wrappers that read or write live sysregs versus cached context fields.

## Integration Points
- Called from nested-injection paths in `emulate-nested.c` and from generic event commit logic in `guest.c`.
- The world-switch code depends on this file to finalize architectural guest state before re-entry.

## Risks
- Exception-entry PSTATE synthesis is architecture-heavy and easy to regress when new bits like PAN, SSBS, or TCO gain new semantics.
- AArch32 handling only covers the modes KVM currently injects; future exception types would need explicit extension.

## Test/Build Signals
- The file has compile-time protection against being built outside hyp variants.
- Functional validation relies on guest exception-entry behavior, especially nested EL2, AArch32 abort/undef paths, and single-step interactions.
