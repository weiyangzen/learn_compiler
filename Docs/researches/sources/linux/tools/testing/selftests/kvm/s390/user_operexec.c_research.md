# Research: sources/linux/tools/testing/selftests/kvm/s390/user_operexec.c

## Purpose
This s390x selftest verifies forwarding of operation exceptions to userspace for instruction 0 and broader operation-exception cases controlled by `KVM_CAP_S390_USER_INSTR0` and `KVM_CAP_S390_USER_OPEREXEC`.

## Important APIs/data structures
The guest snippets are single invalid instruction words: `0x0000` for instruction 0 and `0x0807` for another operation-exception instruction. Tests enable VM capabilities through `__vm_enable_cap()` and inspect `vcpu->run->s390_sieic.icptcode` and `ipa`.

## Control flow
`test_user_instr0()` enables `KVM_CAP_S390_USER_INSTR0`, runs instruction 0, and expects a SIEIC operation-exception exit with IPA 0. `test_user_operexec()` enables `KVM_CAP_S390_USER_OPEREXEC`, verifies `0x0807` exits as an operation exception, then verifies USER_OPEREXEC also covers instruction 0. `test_user_operexec_combined()` enables both capabilities in both orders and confirms operation-exception forwarding still works.

## Dependencies
The test requires at least `KVM_CAP_S390_USER_INSTR0`; USER_OPEREXEC is expected to be enableable when tested. It depends on SIE intercept constants, KVM selftest VM helpers, and kselftest result output.

## Integration points
This file focuses on userspace-visible SIEIC exits rather than guest recovery. It validates capability behavior after vCPU creation because capabilities are enabled after `vm_create_with_one_vcpu()`.

## Risks
The main function only gates on USER_INSTR0, so a kernel with USER_INSTR0 but without USER_OPEREXEC would fail the later capability enable assertions. Expected IPA values depend on the intercepted instruction encoding.

## Test/build signals
The plan has three results: instr0, operexec, and combined. Passing means each invalid instruction exits to userspace with `ICPT_OPEREXC` and the expected IPA.
