# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_int_ctl_test.c

## Purpose
This nested SVM test verifies simultaneous use of L1-provided virtual interrupts and L0-provided real interrupts. It ensures L2 receives both when virtual interrupt masking and intercepts are configured to allow delivery.

## Important APIs/Data Structures
The important structure is `struct svm_test_data` and its VMCB. The test edits `vmcb->control.int_ctl`, `int_vector`, and intercept bits for `INTERCEPT_INTR` and `INTERCEPT_VINTR`. It uses x2APIC ICR writes and guest exception handlers for two vectors.

## Control Flow
L1 enables x2APIC, sets up L2, disables virtual interrupt masking, clears interrupt intercepts, and injects a pending virtual interrupt through V_IRQ. L2 sends itself a real APIC interrupt, executes `sti_nop()`, verifies both handlers fired, and exits with `vmcall`. Host only needs to run to `UCALL_DONE`.

## Dependencies
The test requires SVM support and KVM nested SVM handling. It depends on APIC helpers and exception handler installation.

## Integration Points
It integrates nested VMCB interrupt-control fields, local APIC interrupt routing, and guest IDT handler delivery.

## Risks
Interrupt timing is central: IF state, V_IRQ priority, and intercept bits must stay coherent. Any helper change that masks interrupts or alters x2APIC setup can invalidate the assumptions.

## Test/Build Signals
Success is `UCALL_DONE` after both `vintr_irq_called` and `intr_irq_called` are true. The test skips without SVM.
