# Research: sources/linux/arch/mips/kvm/stats.c

## Purpose
This file implements optional COP0 access histogram reporting for KVM/MIPS. It is a debug-only visibility layer rather than execution logic.

## Important APIs/Data Structures
- `kvm_cop0_str[]` maps COP0 register indices to human-readable names.
- `kvm_mips_dump_stats(struct kvm_vcpu *vcpu)` prints the per-register/per-select counters stored in `vcpu->arch.cop0.stat`.
- The statistics array dimensions are implied by `N_MIPS_COPROC_REGS` and `N_MIPS_COPROC_SEL`.

## Control Flow
- If `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS` is disabled, `kvm_mips_dump_stats()` compiles to a no-op.
- When enabled, the function prints a banner for the VCPU, then double-loops over COP0 register indices and select values, emitting only nonzero counters.

## Dependencies
- Depends on generic KVM VCPU structures and on COP0 access counters being maintained elsewhere in the MIPS KVM implementation.
- Build-time behavior depends on `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS`, which is defined in `Kconfig`.

## Integration Points
- Called from `kvm_arch_vcpu_destroy()` in `mips.c`, so the histogram is emitted when a VCPU is destroyed.
- The register naming table gives context to any code elsewhere that increments `vcpu->arch.cop0.stat[][]`.

## Risks
- The names table is fixed-size and index-based, so any mismatch with the actual COP0 numbering or tracked counter layout would produce misleading diagnostics.
- Because logging happens at teardown, high-volume output from very active guests can make destruction noisy.
- If the counter-maintenance paths are incomplete, the histogram can create false confidence by looking sparse rather than obviously wrong.

## Test/Build Signals
- Enabling `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS` and destroying a VM/VCPU should produce the histogram output.
- The absence of output with the option disabled is expected and confirms the debug guard is working.
