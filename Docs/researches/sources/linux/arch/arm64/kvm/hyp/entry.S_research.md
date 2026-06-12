# Research: sources/linux/arch/arm64/kvm/hyp/entry.S

## Purpose
This assembly file implements low-level guest world-switch entry and exit for the ARM64 hypervisor path. It saves host hyp context, restores guest register state, executes `eret`, then captures guest state again on exit and restores hyp context.

## Important APIs/Data Structures
- Main symbol: `__guest_enter`.
- Internal labels `__guest_exit`, `__guest_exit_panic`, and `__guest_exit_restore_elr_and_panic` form the exit and panic-recovery path.
- It uses shared context layouts such as `VCPU_CONTEXT`, `CPU_XREG_OFFSET`, and per-CPU `kvm_hyp_ctxt`.

## Control Flow
- `__guest_enter` saves callee-saved hyp registers and `sp_el0`, checks pending asynchronous exceptions, and aborts entry early with `ARM_EXCEPTION_IRQ` if needed.
- It marks the loaded vCPU, switches MTE and pointer-auth state to the guest, restores guest `sp_el0`, restores all guest GPRs, and returns with `eret`.
- The exit path stores all guest GPRs and `sp_el0`, switches pointer-auth and MTE back to hyp, restores hyp registers, clears the loaded-vCPU marker, and returns an encoded exit reason.
- RAS and non-RAS SError paths preserve or force pending abort state so higher layers can inject or report it correctly.

## Dependencies
- Heavily depends on assembler macros from `asm/kvm_asm.h`, `asm/kvm_mte.h`, `asm/kvm_ptrauth.h`, and FPSIMD register-layout headers.
- Uses alternative patching for PAN and RAS-specific sequences.

## Integration Points
- `hyp-entry.S` vectors branch into `__guest_exit`.
- Host-side exit handling consumes the encoded return value from `__guest_enter`.
- Panic fixups interact with `__kvm_unexpected_el2_exception()` in `hyp/include/hyp/switch.h`.

## Risks
- This code is extremely order-sensitive; register save/restore or system-register sequencing bugs can corrupt either host or guest context.
- The single-instruction unmask window for non-RAS SError handling is intentionally narrow and fragile.
- Pointer-auth and MTE switching happen here because moving them into C would be unsafe.

## Test/Build Signals
- Build-time validation comes from assembler symbols, macro expansion, and exception-table entries.
- Runtime failures tend to be catastrophic and surface as hyp panic, guest corruption, or bad exit codes rather than graceful errors.
