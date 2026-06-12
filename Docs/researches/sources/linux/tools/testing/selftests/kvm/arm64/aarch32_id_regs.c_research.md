# Research: sources/linux/tools/testing/selftests/kvm/arm64/aarch32_id_regs.c

## Purpose
This test verifies KVM behavior for AArch32 ID registers exposed through their AArch64 system-register views on AArch64-only systems. It checks that guests read zero and userspace writes are either ignored or rejected as specified by each register category.

## Important APIs/data structures
`BAD_ID_REG_VAL` is the attempted write value. `guest_main()` reads many AArch32 ID registers with `read_sysreg_s()` and asserts zero. `raz_wi_reg_ids[]` lists registers that should read-as-zero/write-ignored from userspace. `raz_invariant_reg_ids[]` lists registers that should read zero and reject writes with `EINVAL`. `vcpu_aarch64_only()` gates the test using `ID_AA64PFR0_EL1.EL0`.

## Control flow
`main()` creates one vCPU, requires an AArch64-only vCPU, then runs userspace RAZ/WI checks, userspace RAZ/invariant rejection checks, and finally runs the guest RAZ checks. `test_guest_raz()` handles `UCALL_DONE` and guest assertion failures.

## Dependencies
The file depends on `kvm_util.h`, `processor.h`, `test_util.h`, and `linux/bitfield.h`. Runtime depends on arm64 KVM one-reg accessors and system register encodings for AArch32 ID registers.

## Integration points
`Makefile.kvm` builds it as `arm64/aarch32_id_regs`. It uses the standard one-vCPU selftest creation path and `ucall` reporting through the KVM selftest library.

## Risks
The test skips unless the vCPU is AArch64-only. Register classification is hard-coded; architectural or KVM policy changes require updating the two arrays. Incorrect errno handling around `__vcpu_set_reg()` would turn expected invariant rejection into a false failure.

## Test/build signals
Pass requires all selected one-reg reads to return zero, RAZ/WI writes to have no effect, invariant writes to fail with `EINVAL`, and guest execution to reach `UCALL_DONE`.
