# Research: sources/linux/tools/testing/selftests/kvm/s390/ucontrol_test.c

## Purpose
This s390x harness test covers user-controlled KVM VMs created with `KVM_VM_S390_UCONTROL`. It validates privilege/capability requirements, UCAS map/unmap behavior, explicit SIE block access, register synchronization, storage-key instruction handling, disabled features, FLIC attributes, and GSI routing rejection.

## Important APIs/data structures
The `uc_kvm` fixture owns KVM, VM, and vCPU fds, the mapped `struct kvm_run`, the mapped `struct kvm_s390_sie_block`, UCAS memory base/code addresses, and allocated backing memory. Inline guest programs `test_gprs_asm`, `test_mem_asm`, and `test_skey_asm` exercise registers, memory, and storage keys. Helpers wrap `KVM_S390_UCAS_MAP`, `KVM_S390_UCAS_UNMAP`, `KVM_S390_VCPU_FAULT`, SIEIC handling, and FLIC device attributes.

## Control flow
Fixture setup requires `CAP_SYS_ADMIN` and `KVM_CAP_S390_UCONTROL`, creates a UCONTROL VM, maps `kvm_run` and the SIE page, allocates aligned memory, maps the first 4 MiB with UCAS, faults in the base page, and clears the stopped CPU flag. Individual tests check SIE assertion defaults, memory-limit attributes, dirty-log rejection, huge-page capability rejection, user-memory-region ioctl rejection, UCAS map/unmap and translation interception, GPR synchronization through DIAG 0x44 exits, storage-key interception and reexecution, FLIC attribute errno behavior, and adapter GSI routing rejection.

## Dependencies
The file depends on privileged execution with effective `CAP_SYS_ADMIN`, s390 UCONTROL KVM capability, SIE block layout from `sie.h`, kselftest harness fixtures, debug-print helpers, and Linux capability structures.

## Integration points
Unlike normal selftests, this one bypasses high-level VM helpers and drives KVM ioctls directly. It maps the SIE control block from the vCPU fd at `KVM_S390_SIE_PAGE_OFFSET`, handles `KVM_EXIT_S390_UCONTROL` by mapping missing segments, and manipulates SIE intercept controls to permit storage-key instructions.

## Risks
Many tests are privilege-sensitive and will skip without admin capability. Direct SIE-block manipulation is tightly coupled to s390 internals. The storage-key test uses `TEST_REQUIRE` to skip if the kernel keeps intercepting after KSS/ICTL bits are cleared. A stray extra brace appears around `uc_assert_diag44()` in the source excerpt and should be watched in build results.

## Test/build signals
The file uses `TEST_HARNESS_MAIN`, so results are harness-managed rather than manual `ksft_set_plan()`. Expected skip behavior occurs without CAP_SYS_ADMIN or UCONTROL support. Build signals include successful access to `debug_print.h`, `sie.h`, and kselftest harness macros.
