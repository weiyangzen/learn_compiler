# Research: sources/linux/tools/testing/selftests/kvm/x86/debug_regs.c

## Purpose
Tests KVM guest debug support for software breakpoints, hardware instruction and data breakpoints, single-step exits with blocked interrupts, and DR7 global debug disable behavior.

## Important APIs/Data Structures
Uses `struct kvm_guest_debug`, `KVM_CAP_SET_GUEST_DEBUG`, `KVM_GUESTDBG_*` control bits, debug registers DR0-DR7, `KVM_EXIT_DEBUG`, and APIC self-IPI setup.

## Control Flow
The guest executes labeled `int3`, `nop`, data write, a single-step instruction sequence, and a DR access. Host code enables one debug mode at a time, runs the vCPU, validates exit reason, exception vector, RIP, and DR6, then adjusts RIP with `vcpu_skip_insn()`. It repeats hardware breakpoints across DR0-DR3, rolls back data-write RIP to test each slot, and finally disables debugging so the guest reaches `GUEST_DONE`.

## Dependencies
Requires KVM guest debug capability, x2APIC helpers, and reliable symbol labels from inline assembly.

## Integration Points
Validates KVM debug-exit ABI, exception bitmap handling, pending interrupt blocking during single-step, fastpath MSR exit behavior under debugging, and userspace register updates.

## Risks
Instruction length constants are hard-coded. Compiler or assembler changes around labels could invalidate expected RIP values.

## Test/Build Signals
Passes only if every debug exit matches expected vector/RIP/DR6 and final ucall is `UCALL_DONE`.
