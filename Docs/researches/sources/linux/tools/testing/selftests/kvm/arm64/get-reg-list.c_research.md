# Research: sources/linux/tools/testing/selftests/kvm/arm64/get-reg-list.c

## Purpose
This arm64 split file supplies the architecture-specific blessed register lists and register filtering logic for the generic KVM `get-reg-list` split test. It catches regressions in `KVM_GET_REG_LIST` across feature combinations such as vregs, PMU, SVE, pointer authentication, EL2, and EL2 E2H0.

## Important APIs/data structures
`struct feature_id_reg` maps optional registers to feature ID fields. `feat_id_regs[]` filters registers whose presence depends on architectural features. `filter_reg()`, `check_supported_reg()`, `check_reject_set()`, and `finalize_vcpu()` provide hooks consumed by the split host file. Large arrays such as `base_regs[]`, `pmu_regs[]`, `vregs[]`, `sve_regs[]`, `pauth_addr_regs[]`, `pauth_generic_regs[]`, `el2_regs[]`, and `el2_e2h0_regs[]` define expected register sublists. `vcpu_configs[]` enumerates all tested feature combinations.

## Control flow
The generic get-reg-list host logic creates vCPUs with feature sets from `vcpu_configs[]`. This file tells it which sublists require KVM capabilities/features, which sublists require finalization, how to skip dynamically unsupported feature registers, how to reject immutable register writes, and how to print unknown register IDs in a reproducible syntax. SVE finalization is requested before comparing finalized SVE register lists.

## Dependencies
The file depends on `kvm_util.h`, `test_util.h`, `processor.h`, arm64 UAPI register encodings, feature ID field macros, and the split-test data types `struct vcpu_reg_list` and `struct vcpu_reg_sublist` supplied by the generic get-reg-list infrastructure.

## Integration points
`Makefile.kvm` lists `get-reg-list` as a split test, linking the generic `get-reg-list.c` with this arm64 file. This file is the authoritative arm64 expected register inventory for that test.

## Risks
The blessed arrays are large and manually maintained, so duplicates, omissions, or outdated feature gating can create false regressions. DEMUX registers are filtered because their presence depends on host CLIDR state. New KVM UAPI registers must be added to the correct sublist and possibly to feature gating.

## Test/build signals
Pass means the actual `KVM_GET_REG_LIST` output matches the expected sublists for every supported configuration, unsupported feature registers are filtered, and rejected set attempts fail with expected `EPERM`. Unknown registers are printed via `print_reg()` to aid updating the blessed list.
