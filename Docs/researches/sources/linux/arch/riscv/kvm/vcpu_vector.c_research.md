# Research: sources/linux/arch/riscv/kvm/vcpu_vector.c

## Purpose
Manages guest and host vector state for RISC-V KVM and exposes guest vector registers through KVM ONE_REG.

## Important APIs/data structures
- `kvm_riscv_vcpu_vector_reset()`, guest/host save/restore helpers, and vector context allocation/free routines.
- `kvm_riscv_vcpu_vreg_addr()`: decodes a ONE_REG vector register ID into backing storage.
- `kvm_riscv_vcpu_get_reg_vector()` / `..._set_reg_vector()`: userspace register accessors.

## Control flow
- Reset clears VS state, programs `vlenb`, and either zeros guest vector data with `SR_VS_INITIAL` or marks vectors off if the guest ISA lacks `V`.
- Save/restore helpers only touch vector storage when status bits say state is active/dirty and the ISA advertises `V`.
- Allocation reserves separate guest and host vector backing buffers sized by `riscv_v_vsize`.
- ONE_REG access validates register size, rejects unsupported `datap`/invalid IDs, and special-cases `vlenb` as read-only.

## Dependencies
- ISA feature detection via `riscv_isa_extension_available()` and host capability checks.
- Low-level vector save/restore assembly helpers `__kvm_riscv_vector_save/restore`.

## Integration points
- Hooks into KVM vCPU load/save paths for both guest vector context and host clobber protection.
- Userspace can inspect or inject guest vector state for debugging/migration through KVM ONE_REG.

## Risks
- Guest vector buffers must exist whenever vector save/restore occurs; the code warns but otherwise assumes allocation happened.
- `vlenb` is derived from `riscv_v_vsize / 32`, so any mismatch between runtime vector size assumptions and ABI expectations would leak to userspace.

## Test/build signals
- Build gating is `CONFIG_RISCV_ISA_V`.
- Runtime signals are successful guest vector execution, preserved state across exits, and coherent ONE_REG round-trips for CSR and register data.
