# Research: sources/linux/tools/testing/selftests/kvm/x86/private_mem_kvm_exits_test.c

## Purpose
This selftest validates KVM's userspace exit reporting for private memory access faults in software-protected VMs. It covers private access after memslot deletion and private access to a memslot that was not created as private-capable.

## Important APIs/Data Structures
The test uses a `vm_shape` with type `KVM_X86_SW_PROTECTED_VM`, `KVM_MEM_GUEST_MEMFD`, `vm_mem_set_private()`, and `vm_mem_region_delete()`. The key exit payload is `vcpu->run->memory_fault`, particularly `flags`, `gpa`, and `size`, with expected `KVM_MEMORY_EXIT_FLAG_PRIVATE`.

## Control Flow
The guest repeatedly reads from a fixed GVA mapped to `EXITS_TEST_GPA`. In the deleted-memslot case, the host starts the vCPU in a thread after marking the page private, deletes the memslot, then joins and checks the exit. In the non-private-memslot case, the host adds a normal memslot, marks the page private, runs the vCPU, and checks the resulting memory fault.

## Dependencies
The file depends on protected VM support, KVM memory-fault exits, pthreads for the deletion race, and the selftest memory mapping helpers.

## Integration Points
It integrates protected VM memory attributes with KVM_RUN error handling: `_vcpu_run()` may return `EFAULT`, but the run structure still carries `KVM_EXIT_MEMORY_FAULT`.

## Risks
The memslot deletion path is race-sensitive by design. The test assumes the guest's repeated read will encounter the target condition and that the fault granularity is exactly one page.

## Test/Build Signals
Both subtests must produce `KVM_EXIT_MEMORY_FAULT` with private flag, target GPA, and page-sized fault. The test skips when `KVM_X86_SW_PROTECTED_VM` is unavailable.
