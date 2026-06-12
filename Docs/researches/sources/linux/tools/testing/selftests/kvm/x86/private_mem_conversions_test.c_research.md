# Research: sources/linux/tools/testing/selftests/kvm/x86/private_mem_conversions_test.c

## Purpose
This test validates shared/private memory conversion behavior for software-protected VMs backed by `guest_memfd`. It checks explicit GPA conversion, fallocate-backed conversion, host visibility of shared data, private data isolation, and destructive `PUNCH_HOLE` semantics.

## Important APIs/Data Structures
The test uses `KVM_X86_SW_PROTECTED_VM`, `KVM_MEM_GUEST_MEMFD`, `vm_create_guest_memfd()`, `vm_mem_add()`, `vm_guest_mem_fallocate()`, and `vm_set_memory_attributes()`. Guest conversion requests are encoded through `kvm_hypercall_map_gpa_range()` and decoded from `KVM_EXIT_HYPERCALL`. The important constants are `BASE_DATA_GPA`, `PER_CPU_DATA_SIZE`, and `test_ranges[]`.

## Control Flow
`main()` parses memory backing, vCPU count, and memslot count, then calls `test_mem_conversions()`. That creates a protected VM, enables `KVM_CAP_EXIT_HYPERCALL`, creates guest_memfd-backed slots, maps each vCPU's region, and starts one host thread per vCPU. Guest code runs explicit conversion tests twice, with and without fallocate, then runs precise and broad punch-hole tests. Host threads handle conversion hypercalls and validate guest sync requests.

## Dependencies
It depends on protected VM type support, guest_memfd support, KVM hypercall exits, and memory attribute support. It uses pthreads, Linux fallocate flags, and selftest memory backing helpers.

## Integration Points
The file is an integration point between guest conversion hypercalls, userspace-managed memory attributes, guest_memfd allocation, and host HVA access checks. It also verifies guest_memfd lifetime after VM fd close by fallocating after `kvm_vm_free()`.

## Risks
Region alignment, memslot partitioning, and vCPU parallelism are easy to break. Large-page and page-size cases intentionally differ: private large ranges skip some byte-preservation checks because private hole punching can be destructive.

## Test/Build Signals
Success requires all guest and host pattern checks to pass. Failures show as guest assertions, unexpected exit reasons, invalid memslot divisibility, or host pattern mismatches. The test skips unless `KVM_CAP_VM_TYPES` includes `KVM_X86_SW_PROTECTED_VM`.
