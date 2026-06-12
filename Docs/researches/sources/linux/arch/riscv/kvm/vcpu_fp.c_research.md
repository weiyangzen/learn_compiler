# Research: sources/linux/arch/riscv/kvm/vcpu_fp.c

## Purpose
Handles floating-point state policy for RISC-V KVM VCPUs: reset state, guest/host save-restore, and one-reg FPU access.

## Important APIs/Data Structures
- `kvm_riscv_vcpu_fp_reset()`: initializes guest `sstatus.FS` according to guest ISA support.
- Guest/host context movers: `guest_fp_save/restore()` and `host_fp_save/restore()`.
- One-reg handlers: `kvm_riscv_vcpu_get_reg_fp()` and `set_reg_fp()`.
- Uses `struct kvm_cpu_context` FP unions for `f` and `d` formats.

## Control Flow
- Reset sets `FS_INITIAL` if guest `F` or `D` is enabled, otherwise `FS_OFF`.
- Guest save/restore operates only when `FS` indicates state is present, and chooses `D` or `F` helper implementations based on the guest ISA.
- One-reg access validates register size and index, then copies the selected FP register or `fcsr` to/from userspace.

## Dependencies
- Depends on ISA policy from `isa.c` / VCPU ISA bitmap setup.
- Called by `vcpu.c` load/put and by `vcpu_onereg.c`.

## Integration Points
- Any ISA change affecting `F`/`D` support forces a reset path back through this file.
- The fast VCPU context switch path relies on these helpers to preserve host and guest FP state.

## Risks
- FP state save elision depends on `sstatus.FS`; stale dirty/clean tracking would lose state.
- One-reg access must keep `F` and `D` sizing rules consistent with the UAPI.

## Test/Build Signals
- Compiled under `CONFIG_FPU` with stubs elided otherwise.
- Validation comes from guest FP correctness and successful one-reg access to FP state.
