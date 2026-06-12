# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/sysreg-sr.c

## Purpose
This file provides the non-VHE save/restore wrapper for host and guest system-register state when switching between EL1 contexts under EL2 control.

## Important APIs/data structures
- `__sysreg_save_state_nvhe()` saves EL1, common, user, and EL2-return state into a `struct kvm_cpu_context`.
- `__sysreg_restore_state_nvhe()` restores those same register groups, using the saved MIDR and MPIDR values to drive architecture-dependent restore helpers.

## Control flow
- Save is a straight sequence of helper calls that serializes the current EL1/user/return state into the context structure.
- Restore reads `MIDR_EL1` out of the saved context first, then restores EL1/common/user state and the EL2 return state in order.

## Dependencies
- Delegates the real register enumeration to generic KVM hyp helpers such as `__sysreg_save_el1_state()` and `__sysreg_restore_el2_return_state()`.
- Uses `struct kvm_cpu_context` layout from the core arm64 KVM code.

## Integration points
- `switch.c::__kvm_vcpu_run()` uses these wrappers on both the host and guest sides of every world switch.
- Panic and trap paths depend on the saved host context being complete enough for re-entry and diagnostics.

## Risks
- Any omission in the lower-level helper set directly leaks or corrupts context across guest runs.
- Restore semantics are MIDR-sensitive, so mismatched saved CPU identity information would restore the wrong architectural register subset.

## Test/build signals
- The file’s narrow wrapper nature means its main signal is stable call ordering rather than internal assertions.
- The comment explicitly states the non-VHE rule that both host and guest must save everything, which is the behavioral contract this wrapper enforces.
