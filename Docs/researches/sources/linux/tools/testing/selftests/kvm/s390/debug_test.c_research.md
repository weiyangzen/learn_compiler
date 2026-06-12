# Research: sources/linux/tools/testing/selftests/kvm/s390/debug_test.c

## Purpose
This s390x test verifies KVM guest debugging single-step behavior around program and supervisor-call interruptions, including cases involving DIAG, ISKE, and LCTL emulation paths.

## Important APIs/Data Structures
The file uses `struct kvm_guest_debug` with `KVM_GUESTDBG_ENABLE | KVM_GUESTDBG_SINGLESTEP`, `struct kvm_regs`, and lowcore interrupt new PSW slots such as `__LC_PGM_NEW_PSW` and `__LC_SVC_NEW_PSW`. Guest snippets are hand-written assembly labels that trigger specific interruptions.

## Control Flow
`test_step_int_1()` creates a one-VCPU VM, writes a new PSW into lowcore to point at `int_handler`, seeds GPR2, enables single-step debug, and runs the VCPU. `test_step_int()` asserts the exit is `KVM_EXIT_DEBUG` with the expected new PSW. The DIAG-specific case first expects a userspace SIE instruction intercept, injects a program interrupt via `KVM_S390_IRQ`, reruns, and then expects the debug exit.

## Dependencies
It depends on s390 lowcore layout, KVM debug control, `KVM_S390_IRQ`, SIE interception constants from `sie.h`, and KVM selftest helpers for VM creation and register/debug ioctls.

## Integration Points
The test exercises the interaction between KVM guest debug state and multiple interruption sources. DIAG tests userspace emulation interaction, ISKE tests CPUSTAT_KSS handling, and LCTL tests KVM instruction emulation.

## Risks
Inline assembly instruction encodings and lowcore offsets are architecture-specific and brittle if s390 ABI or test helper assumptions change. The `int_handler` is an infinite loop, so incorrect single-step behavior can leave the VCPU in an unexpected run state rather than a clean debug exit.

## Test/Build Signals
The kselftest plan contains five subtests. A pass requires each guest snippet to reach `KVM_EXIT_DEBUG` with PSW mask and address matching the programmed interrupt handler, except the DIAG path also verifies the intermediate SIEIC intercept.
