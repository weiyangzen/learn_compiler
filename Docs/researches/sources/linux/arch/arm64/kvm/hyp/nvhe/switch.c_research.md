# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/switch.c

## Purpose
This file implements the actual host-to-guest and guest-to-host context switch for nVHE systems. It saves/restores sysregs and debug state, loads stage-2, manages trap configuration, handles guest exits, and provides the final panic path when EL2 encounters an unrecoverable exception.

## Important APIs/data structures
- Per-CPU `kvm_host_data`, `kvm_hyp_ctxt`, and `kvm_hyp_vector` are the core non-VHE execution state.
- `__activate_traps()` / `__deactivate_traps()` program EL2 trap registers, debug settings, VBAR, and workaround-specific EL1 state ordering.
- `__hyp_vgic_restore_state()` / `__hyp_vgic_save_state()` switch virtual GIC CPU interface state.
- `__kvm_vcpu_run()` is the main guest run loop.
- `hyp_panic()` and `hyp_panic_bad_stack()` are the fatal exception exits.

## Control flow
- `__kvm_vcpu_run()` optionally fixes IRQ priority masking, saves host sysregs/debug buffers, adjusts the guest PC, restores guest state, loads guest stage-2, activates traps, restores VGIC/timer/debug context, and enters the guest.
- Guest exits loop through `fixup_guest_exit()`, which selects the handler table for protected vs non-protected guests and may handle the exit entirely in EL2 before retrying guest entry.
- On final exit, the file saves guest state, disables timer/VGIC traps, restores host stage-2 and host sysregs/debug state, restores PMU state if needed, and returns an exit code to the host.
- Panic flow unwinds partial guest state if a vCPU was running, captures backtrace data, and returns to the host panic handler via `__hyp_do_panic`.

## Dependencies
- Depends on `sysreg-sr.c`, `timer-sr.c`, `sys_regs.c`, VGIC helpers, debug/FPSIMD/SVE helpers, and stage-2 loading helpers from generic KVM hyp code.
- Protected guest exits rely on `pkvm.c::kvm_handle_pvm_hvc64()` and `sys_regs.c` restricted handler tables.
- Backtrace preparation uses `stacktrace.c`.

## Integration points
- Called from `hyp-main.c` to run both direct host vCPUs and protected hyp-mirrored vCPUs.
- The trap vector address chosen here comes from `mm.c::pkvm_cpu_set_vector()` and the host vector installed by `host.S`.
- Panic exits ultimately route through the assembly host return logic in `host.S`.

## Risks
- The ordering of sysreg restore, stage-2 load, trap activation, and workaround barriers is tightly coupled to CPU errata and translation-regime correctness.
- Protected guests are explicitly invalidated if EL2 catches them entering AArch32 unexpectedly.
- Missing save/restore coverage for PMU, debug, SPE, FPSIMD, or VGIC state would leak host or guest state across the boundary.

## Test/build signals
- Handler tables are split for protected and non-protected guests, showing configuration-sensitive behavior at runtime.
- Comments cite specific Cortex-A57/A72 and speculative-AT errata, which are the key maintenance signals for the ordering here.
- Panic preparation is unconditional and always emits backtrace metadata, which is the main diagnostic signal when this path fails.
