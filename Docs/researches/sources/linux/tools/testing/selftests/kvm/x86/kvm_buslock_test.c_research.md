# Research: sources/linux/tools/testing/selftests/kvm/x86/kvm_buslock_test.c

## Purpose
Tests `KVM_CAP_X86_BUS_LOCK_EXIT` by generating split-lock atomic operations in L1 and optionally L2 and verifying each bus lock causes a userspace exit.

## Important APIs/Data Structures
Uses a two-cache-line aligned buffer, an `atomic_t *` spanning cache lines, `KVM_BUS_LOCK_DETECTION_EXIT`, `KVM_EXIT_X86_BUS_LOCK`, and nested VMX/SVM setup helpers.

## Control Flow
The guest performs 100 atomic increments that split cache lines, then enters L2 if nested virtualization exists and repeats. Host enables bus-lock exits before vCPU creation, allocates nested data, runs the vCPU, counts bus-lock exits, and checks the guest counter is incremented according to Intel trap-like versus AMD fault-like behavior. Completion is signaled by L2 or L1 `GUEST_DONE`.

## Dependencies
Requires bus-lock exit capability and optional VMX/SVM nested support.

## Integration Points
Covers KVM bus-lock exit delivery, architecture-specific instruction completion semantics, global synchronization from guest memory, and nested bus-lock propagation.

## Risks
The test assumes the split atomic reliably generates bus locks. Architecture-specific trap/fault semantics must match `host_cpu_is_intel`.

## Test/Build Signals
Passes when bus-lock exit count equals expected generated locks and guest reaches done.
