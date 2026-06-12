# Research: sources/linux/tools/testing/selftests/kvm/s390/cmma_test.c

## Purpose
This s390x test validates CMMA migration support, especially `KVM_S390_GET_CMMA_BITS` behavior and migration-mode interactions with dirty tracking and memslot changes.

## Important APIs/Data Structures
The file uses `KVM_S390_VM_MEM_ENABLE_CMMA`, `KVM_S390_VM_MIGRATION_START`, `KVM_S390_VM_MIGRATION_STATUS`, and `KVM_S390_GET_CMMA_BITS`. `struct kvm_s390_cmma_log` carries `start_gfn`, `count`, `flags`, `remaining`, and userspace `values`. The memory layout has a main slot and a distant `TEST_DATA` slot, with optional `TEST_DATA_TWO` slot for migration-mode invalidation tests.

## Control Flow
Guest assembly executes ESSA instructions to set CMMA state and exits through `diag 0,0,0x501`. Host helpers create barebones VMs, add custom memslots, load the ELF, initialize ucall state, enable CMMA, enable dirty tracking, and enter migration mode. The test list covers basic ioctl errors and peeking, migration-mode enable/disable behavior, initially dirty CMMA pages, and skipping holes while draining dirty CMMA state from sparse memslots.

## Dependencies
The test requires s390 KVM support, `KVM_CAP_SYNC_REGS`, `KVM_CAP_S390_CMMA_MIGRATION`, and machine-level CMMA support detected by probing `KVM_S390_VM_MEM_ENABLE_CMMA` on a temporary VM. It depends on low-level s390 ESSA instruction behavior and KVM selftest memory slot helpers.

## Integration Points
The custom memslot setup deliberately bypasses the default VM layout so `GET_CMMA_BITS` can observe gaps between slots. Dirty tracking is integrated with migration mode: all memslots must have `KVM_MEM_LOG_DIRTY_PAGES`, and adding or changing slots without dirty logging turns migration mode off.

## Risks
The test relies on exact GFN layout and CMMA dirty-drain semantics. Incorrect slot ordering, page counts, or dirty tracking flags can make assertions look like kernel bugs. Running nested without machine CMMA support is expected to skip despite KVM advertising related capabilities.

## Test/Build Signals
`main()` plans four kselftest cases and skips unless required capabilities and machine CMMA are present. PASS lines indicate successful migration-mode checks, basic `GET_CMMA_BITS` error handling, initial dirty enumeration, and hole-skipping behavior.
