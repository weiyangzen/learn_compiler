# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_nested_soft_inject_test.c

## Purpose
This test validates nested SVM event injection for software interrupts and NMIs, especially across intervening faults and nRIP handling. It checks that injected events resume at the correct guest RIP and do not get lost.

## Important APIs/Data Structures
The test uses VMCB fields `event_inj`, `next_rip`, `save.rip`, `save.idtr.base`, `control.clean`, and intercept bits for NMI, HLT, page fault, and undefined instruction. Atomic state tracks NMI sequencing.

## Control Flow
`run_test(false)` injects a software interrupt into L2, expects the handler at `l2_guest_code_int`, exits on VMMCALL, then injects a breakpoint exception while switching to an alternate IDT to force another fault path. `run_test(true)` injects an NMI, exits through the NMI handler, then uses self-NMI and GIF manipulation to validate NMI blocking/unblocking behavior.

## Dependencies
The test requires SVM and NRIPS support. It depends on x2APIC for NMI delivery and guest debug clearing through `vcpu_guest_debug_set()`.

## Integration Points
It integrates nested SVM event injection, guest IDT handlers, APIC NMI delivery, nRIP save, and KVM's event reinjection path.

## Risks
Event ordering is subtle: incorrect `next_rip`, clean bits, or alternate IDT setup can make failures look like generic guest hangs. A two-second alarm bounds the NMI path.

## Test/Build Signals
Both soft-int and NMI subtests must reach `UCALL_DONE`. Failures are guest assertions, timeout, or unexpected ucall command.
