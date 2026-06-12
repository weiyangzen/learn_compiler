# Research: sources/linux/tools/testing/selftests/kvm/x86/tsc_scaling_sync.c

## Purpose
This stress test verifies TSC synchronization across many concurrently created vCPUs when KVM TSC frequency control is enabled. It detects monotonicity failures across shared guest observations.

## Important APIs/Data Structures
The test uses `KVM_CAP_VM_TSC_CONTROL`, `KVM_SET_TSC_KHZ`, `MSR_IA32_TSC`, pthreads, and a shared guest global `tsc_sync`. A spinlock serializes `vm_vcpu_add()` even though KVM itself can handle concurrent execution.

## Control Flow
`main()` creates a VM, sets a test TSC frequency, and starts 20 vCPU threads. The first vCPU sets an initial TSC offset. Each guest repeatedly reads TSC, compares it against the shared value, and reports a sync failure if time appears to go backwards. Host threads count sync failures until each guest completes.

## Dependencies
The test requires KVM TSC control capability, pthreads, and reliable shared global synchronization through the selftest guest mapping.

## Integration Points
It integrates VM-wide TSC scaling, per-vCPU TSC offset, vCPU creation, and guest-visible TSC monotonicity.

## Risks
The shared `tsc_sync` is intentionally racy and used as a stress signal. Scheduling, host TSC stability, and guest duration can influence reproducibility.

## Test/Build Signals
Success requires zero reported failures after all vCPU threads join. Any guest sync event indicating local TSC below prior shared TSC increments the failure count and fails the test.
