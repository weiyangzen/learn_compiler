# Research: sources/linux/tools/testing/selftests/kvm/s390/irq_routing.c

## Purpose
This compact s390x test validates adapter IRQ routing offset bounds. It ensures summary and indicator offsets outside their target page are rejected, while offsets still inside the page are accepted.

## Important APIs/Data Structures
The central structure is `struct kvm_irq_routing` containing one `KVM_IRQ_ROUTING_S390_ADAPTER` entry. The tested fields are `u.adapter.summary_addr`, `summary_offset`, `ind_addr`, and `ind_offset`. The test submits routes through `KVM_SET_GSI_ROUTING`.

## Control Flow
`test()` creates a one-VCPU VM, allocates two guest physical pages, creates an IRQ routing table, and sets summary and indicator addresses to the allocation. It first sets each offset to `4096 * 8` and expects `EINVAL`, then subtracts four bytes and expects success. `main()` gates the test on `KVM_CAP_IRQ_ROUTING` and declares four planned results.

## Dependencies
The test depends on s390 adapter interrupt routing support, KVM selftest allocation helpers, and kselftest result reporting. Guest code only executes a DIAG and loop but is not central to the routing checks.

## Integration Points
It is a direct UAPI validation for the routing ioctl and adapter routing entry layout. It complements broader interrupt tests by focusing only on offset validation against page boundaries.

## Risks
The test assumes a 4 KiB page boundary for offset validation, matching the constants used in the route setup. Any change in adapter routing alignment rules would require updating the expected `EINVAL` and success cases.

## Test/Build Signals
Four TAP results are emitted: summary offset outside, summary offset inside, indicator offset outside, and indicator offset inside. Missing IRQ routing capability skips the entire file.
