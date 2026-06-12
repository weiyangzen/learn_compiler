# Research: sources/linux/arch/arm64/kvm/inject_fault.c

## Purpose
This file injects architectural faults into arm64 KVM guests. It covers synchronous aborts, external aborts, undefined instruction exceptions, size faults, exclusive/atomic access faults, and SError injection for both AArch32 and AArch64, including nested virtualization routing decisions.

## Important APIs/Data Structures
- Target/routing helpers: `exception_target_el()`, `exception_esr_elx()`, `exception_far_elx()`.
- Sync abort injection: `kvm_inject_sync()`, `kvm_inject_sea()`, `kvm_inject_dabt_excl_atomic()`, `kvm_inject_size_fault()`.
- Undefined instruction injection: `kvm_inject_undefined()`.
- SError injection: `kvm_inject_serror_esr()`.
- Internal helpers for AArch32/AArch64-specific formatting: `inject_abt64()`, `inject_abt32()`, `inject_undef64()`, `inject_undef32()`.

## Control Flow
- The file first decides whether an exception targets EL1 or EL2, which matters in nested virtualization.
- Sync abort injection builds the correct ESR/FAR state based on:
  - instruction vs data abort,
  - 32-bit vs 64-bit guest mode,
  - whether the abort occurred during a stage-1 page-table walk,
  - and whether `SCTLR2` features such as EASE/NMEA alter delivery semantics.
- `kvm_inject_sea()` forwards to nested injection when a nested guest should observe the abort at EL2; otherwise it writes guest-visible ESR/FAR and pending-exception flags locally.
- `kvm_inject_serror_esr()` either forwards to nested EL2, defers a nested vSError, emulates direct SError entry, or uses `HCR_VSE` plus `VSESR` depending on masking and target context.

## Dependencies
- Uses ESR bit definitions from `<asm/esr.h>`.
- Uses KVM register and exception helpers from `<asm/kvm_emulate.h>` and nested virtualization helpers from `<asm/kvm_nested.h>`.
- Reads and writes guest system-register state through the vCPU context helpers.

## Integration Points
- Called by abort handling paths in `mmu.c`, MMIO fault paths, and other exception-emulation code when KVM decides to reflect a fault back into the guest.
- Nested virtualization support connects this file to guest-EL2 exception injection helpers rather than only EL1 state manipulation.

## Risks
- Correct delivery depends on subtle architectural routing rules involving `HCR_EL2`, `HCRX_EL2`, current PSTATE, `SCTLR2`, and nested context state.
- AArch32 and AArch64 ESR/FAR formatting are materially different; mixing them would produce architecturally invalid guest exceptions.
- The file intentionally emulates some hardware exception-entry side effects; missing an ESR field or pending flag would diverge from hardware behavior.

## Test/Build Signals
- The code uses `BUG()`, `WARN_ON_ONCE()`, and lockdep assertions to signal impossible modes and calling-context errors.
- Build-time correctness depends on current ESR/HCR/HCRX bit definitions matching the helper logic.
