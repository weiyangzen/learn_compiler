# Research: sources/linux/tools/testing/selftests/kvm/x86/sev_init2_tests.c

## Purpose
This test validates `KVM_SEV_INIT2` for SEV, SEV-ES, and SNP VM types. It checks valid VM type combinations, invalid flags, VMSA feature filtering, and consistency between CPUID and `KVM_CAP_VM_TYPES`.

## Important APIs/Data Structures
The key ABI object is `struct kvm_sev_init`, passed through `KVM_MEMORY_ENCRYPT_OP` using a `struct kvm_sev_cmd`. The test queries `KVM_X86_GRP_SEV/KVM_X86_SEV_VMSA_FEATURES` and uses VM types `KVM_X86_SEV_VM`, `KVM_X86_SEV_ES_VM`, and `KVM_X86_SNP_VM`.

## Control Flow
`main()` opens `/dev/kvm`, requires the VMSA feature device attribute, validates SEV/SEV-ES/SNP CPUID-to-capability consistency, and runs VM type, flag, and feature tests. Valid cases use `test_init2()`, while invalid combinations use `test_init2_invalid()` and expect `EINVAL`.

## Dependencies
The test depends on the SEV device path, PSP SEV ioctls, KVM VM type support, and CPUID enumeration for SEV, SEV-ES, and SEV-SNP.

## Integration Points
It directly tests the KVM memory-encryption ioctl path rather than using the higher-level SEV launch helpers. It integrates VM creation type with encryption initialization feature negotiation.

## Risks
`KNOWN_FEATURES` intentionally limits positive feature tests because supported VMSA features may have hidden dependencies. Expanding this list without understanding firmware/KVM dependencies could create false failures.

## Test/Build Signals
The test skips if SEV VM types or VMSA feature attributes are unavailable. Failures are ioctl return mismatches, firmware command errors, or CPUID/capability inconsistency.
