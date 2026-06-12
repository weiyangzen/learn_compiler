# Research: sources/linux/arch/riscv/kvm/vcpu_switch.S

## Purpose
Contains the low-level assembly context-switch path between host and guest for RISC-V KVM, plus trap and floating-point save/restore helpers.

## Important APIs/data structures
- `__kvm_riscv_switch_to`: normal guest entry/exit via `sret`.
- `__kvm_riscv_nacl_switch_to`: nested acceleration entry using an `ecall`.
- `__kvm_riscv_unpriv_trap`: trap return path for unprivileged accesses.
- `__kvm_riscv_fp_{f,d}_{save,restore}` under `CONFIG_FPU`.
- Macros save/restore host and guest GPRs and CSR state using `asm-offsets.h` structure offsets.

## Control flow
- Guest entry saves host GPRs, swaps host/guest `sstatus`, `stvec`, `sepc`, and `sscratch`, restores guest GPRs, then executes `sret`.
- Guest exit lands on the temporary `stvec`, saves guest state, restores host CSR/GPR state, and returns to C.
- The unprivileged trap helper stores trap metadata and blindly advances `sepc` by 4.
- FP helpers temporarily enable `SR_FS`, move all FP registers and `fcsr`, then restore host `sstatus`.

## Dependencies
- Depends on exact layout of `struct kvm_vcpu_arch` and FP save areas from generated `asm-offsets.h`.
- Uses privileged CSRs (`SSTATUS`, `STVEC`, `SEPC`, `SSCRATCH`, `HTVAL`, `HTINST`).

## Integration points
- Core execution engine for the KVM vCPU run loop.
- FP helpers are called from higher-level KVM save/restore code when guest/host FP state needs explicit management.

## Risks
- Any offset drift between C structures and assembly offsets is catastrophic.
- The unprivileged trap helper assumes 4-byte instruction length for the faulting access path.
- CSR swap ordering is security- and correctness-sensitive because it governs which privilege context owns traps during transition.

## Test/build signals
- Build signal is assembly linkage against generated offsets and optional `CONFIG_FPU`.
- Runtime signal is basic guest entry/exit stability, correct trap metadata capture, and preserved FP state across VM transitions.
