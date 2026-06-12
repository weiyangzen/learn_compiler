# Research: sources/linux/tools/testing/selftests/kvm/arm64/no-vgic.c

## Purpose
`no-vgic.c` verifies that when a VM is created without configuring a virtual GIC, GICv3/GICv5 system registers and instructions are hidden from the guest and trap as undefined. It also checks that the relevant ID register feature fields are cleared.

## Important APIs/data structures
Macros such as `check_sr_read`, `check_sr_write`, `check_sr_rw`, `check_gicv5_gicr_op`, and `check_gicv5_gic_op` attempt GIC register/instruction accesses and assert `handled` was set by the undefined handler. Guest entry points are `guest_code_gicv3()` and `guest_code_gicv5()`. `guest_undef_handler()` records success and advances PC.

## Control flow
`main()` calls `test_disable_default_vgic()`, probes a VM for GICv3 and GICv5 support via ID registers, then runs a no-vGIC guest for each supported version. Each guest first checks the exposed ID field is zero, then accesses many GIC registers/instructions and requires undefined traps. Non-trappable `ICC_SRE_EL1` accesses are treated specially with nonfatal checks.

## Dependencies
The test depends on `test_util.h`, `kvm_util.h`, `processor.h`, and `arm64/gic_v5.h`. Runtime depends on host GICv3 or GICv5 support and on KVM allowing default VGIC creation to be disabled for the test.

## Integration points
`Makefile.kvm` builds it as `arm64/no-vgic`. It validates the interaction between VM creation policy and guest-visible interrupt-controller architectural state.

## Risks
The register list is extensive and manually maintained. Some `ICC_SRE_EL1` behavior is architecturally allowed not to trap, so the test has special nonfatal logic. If a host supports neither GICv3 nor GICv5, the whole test skips.

## Test/build signals
Pass prints which no-vGIC variants are tested or skipped and reaches `UCALL_DONE` for each supported guest. Missing traps fail with guest assertions naming the register or instruction.
