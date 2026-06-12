# Research: sources/linux/arch/powerpc/kvm/book3s_interrupts.S

## Purpose
This assembly file implements the outer PR-mode guest run loop for Book3S KVM. It saves host state, loads guest state, enters the low-memory trampoline, and on exit restores guest results back into the `kvm_vcpu` before dispatching to the C exit handler.

## Important APIs/Data Structures
- Exported entry point: `__kvmppc_vcpu_run`
- Internal labels:
  - `kvm_start_entry`
  - `kvm_start_lightweight`
  - `kvm_exit_loop`
  - `kvm_loop_heavyweight`
  - `kvm_loop_lightweight`
- Key C helpers:
  - `kvmppc_copy_to_svcpu`
  - `kvmppc_entry_trampoline`
  - `kvmppc_copy_from_svcpu`
  - `kvmppc_handle_exit_pr`
- State exchange uses the shadow vCPU and `struct kvm_vcpu` offsets from `kvm_asm.h`/`asm-offsets.h`.

## Control Flow
- On entry, `__kvmppc_vcpu_run`:
  - saves LR, stack frame, CR, and host non-volatile GPRs,
  - preserves the `vcpu` pointer,
  - loads guest non-volatile GPRs from the vCPU struct.
- `kvm_start_lightweight` then:
  - copies volatile guest state into the shadow vCPU for real-mode access,
  - programs host-visible guest state such as `SPRG3` and the dcbz32 restore flag,
  - loads `VCPU_SHADOW_MSR`,
  - branches into `kvmppc_entry_trampoline`.
- Control returns from the low-memory/high-memory trampoline on guest exit:
  - exit handler id in `r12` is stashed into `VCPU_TRAP`,
  - `kvmppc_copy_from_svcpu` copies guest-updated registers back,
  - guest non-volatile GPRs are stored back into `struct kvm_vcpu`,
  - `kvmppc_handle_exit_pr(vcpu, exit_nr)` decides whether to resume guest or exit to host.
- Resume behavior:
  - `RESUME_GUEST` takes the lightweight loop without reloading non-volatile guest registers.
  - `RESUME_GUEST_NV` reloads non-volatile guest state first via `kvm_loop_heavyweight`.
  - Any other return unwinds the host stack frame and returns to C.

## Dependencies
- Requires the low-memory real-mode trampoline path from `book3s_rmhandlers.S`/`book3s_segment.S`.
- Depends on offset macros from `<asm/kvm_asm.h>` and `<asm/asm-offsets.h>`.
- Uses PACA and SPRG conventions on 64-bit systems.
- Calls into the PR-mode C backend in `book3s_pr.c`.

## Integration Points
- This file is the assembly bridge between `kvmppc_vcpu_run_pr()` in C and the real-mode segment/interrupt trampolines.
- It is tightly coupled to shadow-vCPU layout and the exit codes consumed by `kvmppc_handle_exit_pr()`.
- Endianness-sensitive `SPRG3` loading ties into the guest shared area layout used by userspace and the wider KVM PowerPC ABI.

## Risks
- The code assumes exact agreement between assembly offsets and C structs; a layout mismatch corrupts guest or host register state immediately.
- The split between lightweight and heavyweight re-entry relies on precise return codes from the C exit handler.
- Endian-specific `SPRG3` load paths and `HID5` dcbz32 handling are easy places for subtle CPU-model regressions.
- Because this is the outer run loop, failures here manifest as opaque guest crashes rather than localized functional errors.

## Test/Build Signals
- Build success depends on PowerPC assembly support and the ABI/offset headers matching the C data structures.
- Runtime validation comes from the ability to enter and exit PR guests repeatedly, preserve non-volatile registers correctly, and honor `RESUME_GUEST` vs `RESUME_GUEST_NV`.
- Any regression typically appears as immediate guest entry failure, corrupted guest state after exit, or failure to handle repeated vmexits.
