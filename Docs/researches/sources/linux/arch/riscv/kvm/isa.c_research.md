# Research: sources/linux/arch/riscv/kvm/isa.c

## Purpose
Defines the policy layer that maps KVM’s RISC-V ISA extension IDs to architectural extension IDs and decides which extensions guests may expose or disable.

## Important APIs/Data Structures
- `kvm_isa_ext_arr[]`: master translation table from `KVM_RISCV_ISA_EXT_*` to `RISCV_ISA_EXT_*`.
- `kvm_riscv_base2isa_ext()`: reverse lookup for base extensions.
- `__kvm_riscv_isa_check_host()`: validates that a host supports a requested KVM extension and optionally returns the guest-visible base extension ID.
- `kvm_riscv_isa_enable_allowed()` / `disable_allowed()`: policy gates.

## Control Flow
- Host checks bound the KVM extension ID, apply special handling for `SMNPM` vs host `SSNPM`, and then query host support.
- Enable/disable policy uses switch-based exceptions for hard architectural constraints, cross-extension dependencies, host feature controls, and vector/pointer-masking nuances.

## Dependencies
- Uses generic cpufeature queries, page-table capability helpers, and vector-state policy.
- Called by `vcpu_onereg.c` when constructing or mutating guest ISA state.

## Integration Points
- Governs both default guest ISA population and the allowed surface of KVM one-reg ISA configuration.
- Indirectly affects FPU/vector reset and VCPU config behavior because those depend on the chosen ISA bitmap.

## Risks
- This file is a policy choke point; stale rules here can expose unsupported guest features or forbid legitimate ones.
- The large static mapping table must stay synchronized with KVM UAPI numbering and architectural extension enums.

## Test/Build Signals
- Compile-time coverage is simple, but behavioral validation depends on one-reg ISA exposure and guest boot behavior under different host feature sets.
- Host probe failures surface as `-ENOENT` to callers.
