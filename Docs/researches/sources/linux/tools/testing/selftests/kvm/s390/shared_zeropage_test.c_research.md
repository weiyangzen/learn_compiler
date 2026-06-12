# Research: sources/linux/tools/testing/selftests/kvm/s390/shared_zeropage_test.c

## Purpose
This selftest verifies that executing s390 storage-key instructions in a KVM VM disables shared zeropage use for the process. It checks both existing shared zeropages and future zero-page mappings.

## Important APIs/data structures
`guest_code()` executes `sske` on address 0 and exits with `GUEST_DONE()`. `maps_shared_zeropage()` uses the `PAGEMAP_SCAN` ioctl with `PAGE_IS_PFNZERO` and `PAGE_IS_PRESENT` masks to detect whether a host virtual page maps the shared zeropage. The host allocates three anonymous read-only zero pages outside the VM.

## Control flow
`main()` maps three pages, disables THP for the range, opens `/proc/self/pagemap`, and first requires that reading page0 can be detected as a shared zeropage. It creates a VM, reads page1, and expects page1 to map the shared zeropage. After running the guest storage-key instruction, it expects page1 no longer to map the shared zeropage and expects a fresh read of page2 not to create a new shared zeropage.

## Dependencies
The test depends on the Linux pagemap scan UAPI, `PAGE_IS_PFNZERO`, `/proc/self/pagemap` access, s390 storage-key instruction behavior, and KVM VM creation with ucall support.

## Integration points
Although the observed memory is not mapped into the VM, the test targets a process-wide side effect of KVM enabling storage-key handling. KVM guest execution is the trigger that should unshare and disable shared zeropages in the process.

## Risks
The test skips if shared zeropages cannot be detected, which can happen due to kernel configuration or pagemap access restrictions. THP is only best-effort disabled. The exact process-wide zeropage behavior is kernel-MM dependent.

## Test/build signals
The kselftest plan has three checks: shared zeropages enabled after VM creation, gone after storage-key execution, and disabled for future zero reads.
