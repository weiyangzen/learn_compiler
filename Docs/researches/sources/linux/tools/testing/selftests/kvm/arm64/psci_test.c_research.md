# Research: sources/linux/tools/testing/selftests/kvm/arm64/psci_test.c

## Purpose
`psci_test.c` validates KVM’s arm64 PSCI implementation. It covers CPU_ON state reset behavior, SYSTEM_SUSPEND exits, and PSCI v1.3 SYSTEM_OFF2 hibernate-off shutdown events.

## Important APIs/data structures
SMCCC wrappers include `psci_cpu_on()`, `psci_affinity_info()`, `psci_system_suspend()`, `psci_system_off2()`, and `psci_features()`. `setup_vm()` creates a two-vCPU VM with `KVM_ARM_VCPU_PSCI_0_2`. `CPU_ON_ENTRY_ADDR` and `CPU_ON_CONTEXT_ID` are expected target reset values. Host test functions are `host_test_cpu_on()`, `host_test_system_suspend()`, and `host_test_system_off2()`.

## Control flow
`main()` requires `KVM_CAP_ARM_SYSTEM_SUSPEND`, then runs the three host tests. CPU_ON powers off the target vCPU, has the source vCPU call PSCI CPU_ON, waits for affinity state ON, and checks target PC/X0. SYSTEM_SUSPEND enables the KVM cap and expects `KVM_EXIT_SYSTEM_EVENT` of type suspend. SYSTEM_OFF2 verifies PSCI version, runs guest calls with valid and invalid hibernate-off arguments, restarts the source vCPU after shutdown events, and expects two shutdown exits before guest done.

## Dependencies
The file depends on Linux PSCI constants, ARM MPIDR helpers, `kvm_util.h`, `processor.h`, and `test_util.h`. It requires KVM PSCI support and system suspend capability.

## Integration points
`Makefile.kvm` builds it as `arm64/psci_test`. It exercises both guest SMCCC PSCI calls and host-side KVM UAPI state/event observation.

## Risks
The tests assume a two-vCPU topology and PSCI version/features that expose the relevant calls. SYSTEM_OFF2 is gated by PSCI version and depends on event data flags. The CPU_ON test is a regression-oriented race check; reading target registers too early or changing PSCI synchronization can affect results.

## Test/build signals
Pass requires correct CPU_ON target register state, one suspend system event, two shutdown events with `KVM_SYSTEM_EVENT_SHUTDOWN_FLAG_PSCI_OFF2`, and final guest `UCALL_DONE`.
