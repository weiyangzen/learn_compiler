# Research: sources/linux/tools/testing/selftests/kvm/s390/keyop.c

## Purpose
This s390x selftest validates the `KVM_S390_KEYOP` ioctl and storage-key get/set behavior for RRBE, ISKE, and SSKE operations across a buffer of guest pages.

## Important APIs/Data Structures
The test uses `KVM_S390_GET_SKEYS`, `KVM_S390_SET_SKEYS`, `KVM_S390_KEYOP`, and `KVM_S390_VCPU_FAULT`. `struct kvm_s390_skeys` transfers per-page storage keys, while `struct kvm_s390_keyop` performs one key operation at a guest address. Static arrays `tmp`, `old`, and `expected` hold observed and expected key bytes for `BUF_PAGES` pages.

## Control Flow
`run_test()` creates a barebones ucontrol-capable VM with guest memory, adds a VCPU, verifies storage keys are initially disabled, clears buffers, then invokes the selected scenario. Each test is repeated for several "fault-in location" values; `fault_in_buffer()` optionally pre-faults pages before or during key operations. `test_init()` verifies basic set/get. `test_rrbe()` clears reference bits and checks returned old R/C bits. `test_iske()` reads keys without modifying them. `test_sske()` writes inverted key values and verifies old/new states.

## Dependencies
The file requires `KVM_CAP_S390_KEYOP` and `KVM_CAP_S390_UCONTROL`. It depends on s390 storage key semantics, KVM selftest barebones VM helpers, and kselftest TAP reporting.

## Integration Points
The test exercises both bulk storage-key ioctls and per-page KEYOP on the same pages, with optional `KVM_S390_VCPU_FAULT` calls to cover resident and nonresident page paths.

## Risks
Expected key patterns intentionally ignore the low bit returned by KEYOP, which must remain zero. Fault-in timing is a major coverage dimension; bugs may appear only when pages are materialized before, during, or after key operations. The fixed buffer layout assumes `GUEST_PAGES` has enough pages for `BUF_START_GFN`.

## Test/Build Signals
`main()` plans the sum of all fault-in variants across four operations. A pass means every operation's returned old key and persisted new key match expectations for each fault-in location.
