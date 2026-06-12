# Research: sources/linux/arch/riscv/kvm/vcpu_onereg.c

## Purpose
Implements the RISC-V KVM `GET_ONE_REG`, `SET_ONE_REG`, and register-list surface for VCPU configuration, core state, CSRs, ISA extensions, FP/vector/timer state, and SBI state.

## Important APIs/Data Structures
- `kvm_riscv_vcpu_setup_isa()`: seeds the default guest ISA bitmap from host support and policy.
- Per-class getters/setters for config, core, general CSR, AIA CSR, Smstateen CSR, and ISA extensions.
- Register-list builders: `copy_*_reg_indices()` and `kvm_riscv_vcpu_copy_reg_indices()`.
- `kvm_riscv_vcpu_num_regs()`, `kvm_riscv_vcpu_set_reg()`, `kvm_riscv_vcpu_get_reg()`: public entry points.

## Control Flow
- Setup iterates all KVM ISA extension IDs, admits host-supported ones allowed by policy, and sets the guest ISA bitmap.
- Setters validate type/size, copy values from userspace, enforce pre-first-run restrictions where appropriate, and mark `csr_dirty` when CSR-visible state changes.
- Register enumeration sums and emits IDs for config, core, CSR, timer, FP, vector, ISA extension, and SBI surfaces, omitting unsupported optional groups.

## Dependencies
- Depends heavily on `isa.c`, `vcpu_fp.c`, AIA CSR helpers, vector/timer/SBI helpers, and generic user-copy APIs.
- Called from ioctl handlers in `vcpu.c`.

## Integration Points
- This file is the main userspace control plane for shaping VCPU architectural state before and after execution.
- It also enforces invariants used by fast paths, such as requiring `csr_dirty` after CSR mutations.

## Risks
- The one-reg ABI is wide and heterogeneous; type/size mistakes can easily create userspace-visible incompatibilities.
- ISA mutability rules are subtle and differ between single-letter, multi-letter, enable, and disable paths.
- Register-list generation must stay synchronized with getter/setter coverage or userspace tooling will probe invalid IDs.

## Test/Build Signals
- Successful `KVM_GET/SET_ONE_REG` and `KVM_GET_REG_LIST` behavior is the primary validation path.
- Many failures return specific errno values like `-ENOENT`, `-EINVAL`, `-EBUSY`, and `-EFAULT`, which makes ABI debugging clearer.
