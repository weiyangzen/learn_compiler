# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_ipi.c

## Purpose
Tests Hyper-V synthetic cluster IPI hypercalls, including normal, fast, and XMM-fast forms, sparse-bank VP sets, and all-processor VP sets.

## Important APIs/Data Structures
Uses `HVCALL_SEND_IPI`, `HVCALL_SEND_IPI_EX`, `KVM_CAP_HYPERV_SEND_IPI`, `struct hv_send_ipi`, `struct hv_send_ipi_ex`, VP set structures, and `ipis_rcvd[]` counters.

## Control Flow
The VM has one sender vCPU and two receiver vCPUs with VP indexes 2 and 65. Receiver threads enable x2APIC/Hyper-V, signal readiness, halt, and count interrupts in `guest_ipi_handler()`. The sender issues a sequence of IPI hypercalls targeting receiver 1, receiver 2, both receivers, and all receivers, checking counters after each stage. Host verifies stage order and cancels receiver threads at completion.

## Dependencies
Requires Hyper-V send-IPI capability, pthreads, x2APIC, and Hyper-V CPUID setup.

## Integration Points
Covers Hyper-V IPI delivery, APIC EOI MSR, XMM input helper, high VP IDs crossing 64-bit banks, and multi-vCPU threading.

## Risks
Uses busy waits and asynchronous thread cancellation. Timing delays are heuristic and could be noisy on overloaded hosts.

## Test/Build Signals
Passing means each staged hypercall increments exactly the intended receiver counters and final sender ucall is `UCALL_DONE`.
