# Research: sources/linux/tools/testing/selftests/kvm/x86/xapic_ipi_test.c

## Purpose
This test verifies that xAPIC IPIs can wake a halted vCPU, including while the process pages backing KVM APIC access state are migrated across NUMA nodes. It is a long-running robustness test for APIC access page handling.

## Important APIs/Data Structures
The central shared object is `struct test_data_page`, which records APIC IDs, HLT/wake counts, IPI counts, migration counts, ICR values, and diagnostic APIC state. Host threads use `struct thread_params`. Optional migration uses `migrate_pages()` and NUMA node masks.

## Control Flow
The halter vCPU enables xAPIC, records its APIC ID, then loops executing `safe_halt()` and counting wakes. The sender vCPU sends physical fixed IPIs to the halter and waits for IPI receipt, wake count, and new halt count before sending the next. The host starts both vCPUs, optionally migrates process pages for a configured duration, then cancels threads and validates halt-exit accounting.

## Dependencies
The test depends on pthreads, xAPIC helpers, APIC default GPA mapping, optional NUMA migration support, and host availability of multiple NUMA nodes when `-m` is used.

## Integration Points
It integrates APIC MMIO access, IPI delivery, HLT wakeups, APIC access page movement by the memory manager, and KVM stats such as `halt_exits`.

## Risks
The migration mode is environment-sensitive and intentionally fails if fewer than two NUMA nodes are available. Time-based progress checks can fail on extremely overloaded systems.

## Test/Build Signals
Success is continuous growth in IPI, HLT, and wake counters and consistent halt-exit accounting. Guest assertion output includes detailed APIC and migration counters for diagnosis.
