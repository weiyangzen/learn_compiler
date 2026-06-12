# Research: sources/linux/tools/testing/selftests/kvm/s390/cpumodel_subfuncs_test.c

## Purpose
This s390x selftest compares CPU subfunction data returned by KVM's CPU model ioctl with subfunction query results obtained by executing the corresponding machine instructions directly.

## Important APIs/Data Structures
`struct kvm_s390_vm_cpu_subfunc cpu_subfunc` stores KVM-reported subfunction bitmaps from `KVM_S390_VM_CPU_MACHINE_SUBFUNC` under `KVM_S390_VM_CPU_MODEL`. `struct testdef` maps a subfunction name, KVM bitmap pointer, bitmap size, inline-assembly query function, and required facility bit. Query helpers cover PLO, KMAC/KMC/KM/KIMD/KLMD, KMCTR/KMF/KMO/PCC, PRNO, KMA, KDSA, SORTL, DFLTCC, and PFCR.

## Control Flow
`main()` creates a VM, zeroes and fills `cpu_subfunc` through the device attribute getter, then iterates `testlist`. If `test_facility()` reports the required facility, it allocates a comparison buffer, runs the matching assembly query into that buffer, compares it with the KVM CPU model data using `memcmp()`, and reports pass. Otherwise the subtest is skipped.

## Dependencies
The file depends on s390 facility probing from `facility.h`, KVM selftest VM helpers, and compiler support for s390 inline assembly instruction encodings. The KVM behavior under test is intentionally not masked further by the test because comments state KVM reports machine instruction query data directly.

## Integration Points
The test bridges KVM device attributes and real CPU instruction query interfaces. It validates that the CPU model exposed to userspace matches the host-visible subfunction state for each installed facility.

## Risks
Facility gating must match the queried instruction family; otherwise unavailable instructions could fault or produce meaningless results. The test assumes KVM does not mask subfunction data in the CPU model, so future policy changes would require updated expectations rather than simple `memcmp()` equality.

## Test/Build Signals
The kselftest plan has one entry per `testlist` item. Installed facilities must pass exact bitmap comparison; missing facilities are reported as skips.
