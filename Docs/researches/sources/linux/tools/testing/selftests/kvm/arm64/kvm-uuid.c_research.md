# Research: sources/linux/tools/testing/selftests/kvm/arm64/kvm-uuid.c

## Purpose
`kvm-uuid.c` verifies that the arm64 vendor hypervisor UID SMCCC call returns KVM’s expected UUID values to the guest.

## Important APIs/data structures
The expected UUID words are `ARM_SMCCC_VENDOR_HYP_UID_KVM_REG_0` through `_REG_3`. `guest_code()` calls `do_smccc(ARM_SMCCC_VENDOR_HYP_CALL_UID_FUNC_ID, ...)` and compares result registers `a0` through `a3`.

## Control flow
`main()` creates one VM/vCPU, runs the guest once, and handles `UCALL_DONE` or `UCALL_ABORT`. The guest performs the SMCCC call, asserts all four return words, and finishes.

## Dependencies
The file depends on `<linux/arm-smccc.h>`, `<asm/kvm.h>`, `kvm_util.h`, and `processor.h`. Runtime depends on KVM’s arm64 vendor hypervisor SMCCC handling.

## Integration points
`Makefile.kvm` builds it as `arm64/kvm-uuid`. It is a targeted companion to the broader `hypercalls.c` test.

## Risks
The test is intentionally narrow: it validates the call UID result but not feature bitmaps or call availability policy. Any official change to the KVM UUID constants requires updating the expected values.

## Test/build signals
Pass is a clean `UCALL_DONE`; guest assertion failure reports which UUID word differed.
