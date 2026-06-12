# Research: sources/linux/tools/testing/selftests/kvm/lib/s390/ucall.c

## Purpose
This file implements s390x-specific ucall extraction for KVM selftests. It treats a specific DIAGNOSE instruction intercept as the guest-to-host ucall transport.

## Important APIs/data structures
The exported API is `ucall_arch_get_ucall(struct kvm_vcpu *vcpu)`. It inspects `struct kvm_run` fields under `run->s390_sieic` and `run->s.regs.gprs`.

## Control flow
On vCPU exit, the function checks for `KVM_EXIT_S390_SIEIC`, instruction intercept code 4, DIAGNOSE IPA prefix `0x83`, and an IPB pattern identifying the selftest ucall diagnose. It extracts the register number from the low IPA bits and returns the pointer value from that GPR. Nonmatching exits return NULL.

## Dependencies
The file depends on s390 KVM run-state layout and generic `kvm_util.h`. The guest-side ucall emitter must use the matching DIAGNOSE encoding.

## Integration points
Generic `get_ucall()` uses this arch hook. s390 guest tests use the diagnose-based ucall path for synchronization and assertions.

## Risks
The extractor is tightly coupled to the instruction encoding and register convention. Other SIE instruction intercepts must not be mistaken for ucalls, so the IPA/IPB checks are essential.

## Test/build signals
Runtime signal is a matching `KVM_EXIT_S390_SIEIC`. Incorrect diagnose encoding results in NULL and likely causes the calling test to report an unexpected exit.
