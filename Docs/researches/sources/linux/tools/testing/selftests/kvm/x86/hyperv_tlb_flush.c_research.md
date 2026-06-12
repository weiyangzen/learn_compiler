# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_tlb_flush.c

## Purpose
Tests Hyper-V remote TLB flush hypercalls for address-space/list and Ex variants, slow and fast forms, targeted and all-processor sets.

## Important APIs/Data Structures
Uses `HVCALL_FLUSH_VIRTUAL_ADDRESS_SPACE`, `HVCALL_FLUSH_VIRTUAL_ADDRESS_LIST`, Ex variants, `struct hv_tlb_flush`, `struct hv_tlb_flush_ex`, `struct test_data`, guest PTE pointers, and worker VP IDs 2 and 65.

## Control Flow
Host creates sender and two worker vCPUs, maps two test pages plus their PTE pages into the guest, and starts worker threads. The sender repeatedly disables workers, swaps two PTEs, issues a flush hypercall for selected processors, sets expected values, and lets workers verify they observe the correct mapping. The sequence covers normal and XMM-fast hypercalls for individual workers, all processors, sparse VP sets, and all VP sets.

## Dependencies
Requires `KVM_CAP_HYPERV_TLBFLUSH`, pthreads, writable guest PTE mappings, Hyper-V CPUID, and x2APIC for worker setup.

## Integration Points
Exercises KVM's Hyper-V TLB shootdown implementation, VP-set parsing, XMM input handling, guest page-table manipulation, and multi-vCPU ordering.

## Risks
Relies on busy-loop delays and memory barriers for synchronization. Incorrect PTE mapping setup can mimic TLB-flush failures.

## Test/Build Signals
Passing requires every stage sync to arrive in order and no worker guest assert.
