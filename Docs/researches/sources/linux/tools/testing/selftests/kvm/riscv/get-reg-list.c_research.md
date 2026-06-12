# Research: sources/linux/tools/testing/selftests/kvm/riscv/get-reg-list.c

## Purpose
This RISC-V KVM selftest checks `KVM_GET_REG_LIST` stability for many VCPU register configurations. It builds expected register sublists for base state, ISA extensions, SBI extensions, floating point, vector state, AIA, cache block size configuration, and SBI state, then lets the common get-reg-list harness compare KVM's visible register list against the blessed expectations.

## Important APIs/Data Structures
Key KVM one-reg IDs include `KVM_REG_RISCV_CONFIG`, `KVM_REG_RISCV_CORE`, `KVM_REG_RISCV_CSR`, `KVM_REG_RISCV_TIMER`, `KVM_REG_RISCV_FP_F`, `KVM_REG_RISCV_FP_D`, `KVM_REG_RISCV_VECTOR`, `KVM_REG_RISCV_ISA_EXT`, `KVM_REG_RISCV_SBI_EXT`, and `KVM_REG_RISCV_SBI_STATE`. The file defines `vcpu_reg_list` configurations through sublists such as `base_regs`, `sbi_base_regs`, `sbi_sta_regs`, `sbi_fwft_regs`, `aia_regs`, `smstateen_regs`, `fp_f_regs`, `fp_d_regs`, and `vector_regs`. `isa_ext_cant_disable[]` tracks host extensions that remain visible even after userspace tries to disable them.

## Control Flow
`finalize_vcpu()` snapshots default ISA extension state, tries to disable all ISA and SBI extensions, records non-disableable ISA extensions, then re-enables the feature required by each selected sublist. Vector registers are special: `override_vector_reg_size()` enables V, reads `vlenb`, and rewrites the vector register IDs to use the runtime vector size. `filter_reg()` removes host-dependent ISA/SBI extension one-reg IDs and conditionally filters AIA CSRs when Ssaia cannot be disabled. Printing helpers translate unknown or changed register IDs into source-like constants for updating the blessed list.

## Dependencies
The test depends on KVM selftest helpers from `kvm_util.h`, `test_util.h`, and RISC-V `processor.h`. It relies on Linux UAPI definitions for RISC-V KVM one-reg IDs and extension IDs. Most of the actual comparison machinery is supplied by the generic get-reg-list infrastructure linked with this architecture file.

## Integration Points
`vcpu_configs[]` is the main export consumed by the shared get-reg-list harness. `print_reg()`, `filter_reg()`, `check_reject_set()`, and `finalize_vcpu()` are architecture hooks that let the common harness format failures, ignore intentionally unstable registers, validate set failures, and prepare feature-specific VCPU state.

## Risks
The expected lists are tightly coupled to UAPI enum growth, so new RISC-V ISA/SBI extensions must update both filters/stringification and configuration lists. Host-dependent feature visibility is easy to misclassify: filtering too much hides regressions, while filtering too little creates false failures across hosts. Vector register sizing depends on `vlenb` being nonzero and power-of-two compatible with the KVM register size encoding.

## Test/Build Signals
Build success requires RISC-V KVM UAPI constants matching the referenced extension IDs. Runtime skips occur when a requested extension is unavailable. A passing run means every enabled feature configuration produces only the expected register IDs and rejects invalid sets with `EINVAL` where expected.
