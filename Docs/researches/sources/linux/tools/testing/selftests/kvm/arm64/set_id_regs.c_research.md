# Research: sources/linux/tools/testing/selftests/kvm/arm64/set_id_regs.c

## Purpose
This selftest validates arm64 KVM support for userspace-written ID registers. It checks writable feature-ID masks, legal and illegal feature field changes, guest-visible register values, implementation-defined ID registers, and whether configured ID state survives architectural vCPU reset.

## Important APIs/Data Structures
- `enum ftr_type`, `struct reg_ftr_bits`, and `struct test_feature_reg` describe each tested ID-register field, signedness, safe direction, exact-value policy, and whether KVM may mutate the field after run.
- `test_regs[]` binds KVM system-register encodings such as `SYS_ID_AA64PFR0_EL1`, `SYS_ID_AA64MMFR*`, `SYS_ID_AA64ISAR*`, and `SYS_ID_AA64ZFR0_EL1` to field tables.
- `KVM_ARM_GET_REG_WRITABLE_MASKS` returns feature-ID writable masks through `struct reg_mask_range`.
- `KVM_CAP_ARM_SUPPORTED_REG_MASK_RANGES` and `KVM_CAP_ARM_WRITABLE_IMP_ID_REGS` gate the test.

## Control Flow
`main()` requires the relevant caps, creates one VM/vCPU, enables writable implementation-defined ID registers, finalizes the vCPUs, detects AArch64-only EL0, sets a kselftest plan, and runs the field tests. `test_vm_ftr_id_regs()` first verifies ioctl parameter validation, then checks every declared feature field is writable, rejects invalid values with `EINVAL`, and accepts computed safe values. MPAM and MTE have targeted compatibility tests for historically special fields. `test_guest_reg_read()` runs `guest_code()`, which syncs each register value back to the host. Finally, `test_reset_preserves_id_regs()` reinitializes the vCPU and verifies ID values still match, ignoring mutable bits.

## Dependencies
The file depends on KVM selftest helpers in `kvm_util.h`, `processor.h`, and `test_util.h`, arm64 sysreg macros and field masks, `linux/bitfield.h`, and kselftest result APIs. Guest communication uses `GUEST_SYNC_ARGS`, `GUEST_DONE`, `get_ucall()`, and `REPORT_GUEST_ASSERT()`.

## Integration Points
It integrates with KVM one-reg access through `vcpu_get_reg()`, `vcpu_set_reg()`, and `__vcpu_set_reg()`, with VM-wide capability enabling through `vm_enable_cap()`, and with arm64 vCPU reset through `aarch64_vcpu_setup()`. The register mask index calculation mirrors KVM's feature-ID range indexing.

## Risks
The field policy tables must track architectural and KVM policy changes; stale safe/invalid assumptions can create false failures. Signed feature fields and "zero is highest" semantics are easy to mishandle. Mutable fields such as GIC support need normalization before comparisons. AArch32 ID registers are skipped on AArch64-only systems because they are RAZ/WI.

## Test/Build Signals
Success is reported through individual `ksft_test_result_pass()` calls plus absence of `TEST_ASSERT` failures. Required host support is signaled by `TEST_REQUIRE()` on the two arm64 caps. Build coverage requires arm64 KVM selftest headers and sysreg definitions that provide all field masks referenced in the tables.
