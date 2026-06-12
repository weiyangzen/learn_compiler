# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_preemption_timer_test.c

## Purpose
This nested VMX test verifies that save/restore of vCPU state does not restart the VMX preemption timer from its original full value. It checks that the partially decayed timer value survives migration.

## Important APIs/Data Structures
The file uses VMX control MSRs, VMCS fields `PIN_BASED_VM_EXEC_CONTROL` and `VMX_PREEMPTION_TIMER_VALUE`, `EXIT_REASON_PREEMPTION_TIMER`, and `struct kvm_x86_state`. Timing is measured with `rdtsc()` shifted by the VMX preemption timer rate from `MSR_IA32_VMX_MISC`.

## Control Flow
L1 checks preemption-timer support, launches L2 once, enables the timer, and resumes L2. L2 waits beyond a threshold, syncs so host saves/restores the VM, then waits for timer expiry. L1 verifies the exit reason and reports L1/L2 observed deadlines. Host validates the timer did not expire too early from L1's view or too late from L2's view and performs save/recreate/load on every sync.

## Dependencies
The test requires VMX and `KVM_CAP_NESTED_STATE`, plus VMX preemption timer support in VMX control MSRs.

## Integration Points
It integrates nested VMX timer state, KVM nested-state migration, TSC-based deadline checking, and VM recreation.

## Risks
Timing thresholds must tolerate host scheduling and TSC differences while still catching full timer restart. If VMX preemption timer support is absent, guest code returns early and the test completes without timer coverage.

## Test/Build Signals
Success is matching register state after restore and deadline assertions at stage 2. Guest aborts or wrong exit reason fail the test.
