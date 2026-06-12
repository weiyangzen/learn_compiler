# Research: sources/linux/tools/testing/selftests/kvm/arch_timer.c

## Purpose
This is the architecture-neutral host driver for KVM architectural timer tests. It parses timer-test options, starts one thread per vCPU, optionally migrates vCPU threads across pCPUs, and delegates VM creation and guest timer behavior to architecture-specific split-test code.

## Important APIs/data structures
The shared globals are `struct test_args test_args`, `struct kvm_vcpu *vcpus[]`, and `struct test_vcpu_shared_data vcpu_shared_data[]`. Host functions include `test_vcpu_run()`, `test_get_pcpu()`, `test_migrate_vcpu()`, `test_vcpu_migration()`, `test_run()`, `parse_args()`, and `main()`. The split integration expects external `test_vm_create()` and `test_vm_cleanup()` from the architecture object.

## Control flow
`main()` parses `-n`, `-i`, `-p`, `-m`, `-o`, and `-e`, requires at least two pCPUs if migration is enabled, creates the VM, runs it, and cleans it up. `test_run()` starts all vCPU runner threads and, if configured, a migration controller thread. Each vCPU thread runs its vCPU once, marks itself done, processes the final ucall, and reports guest assertions if present. The migration thread periodically pins unfinished vCPU threads to random online pCPUs.

## Dependencies
It depends on `timer_test.h`, `ucall_common.h`, pthreads, Linux bitmap helpers, CPU affinity helpers, and architecture-specific split objects. Runtime needs KVM, a working timer implementation, and enough pCPUs for migration mode.

## Integration points
`Makefile.kvm` lists `arch_timer` in `SPLIT_TESTS`, linking this file with `$(ARCH)/arch_timer.c`. The arm64 counterpart provides timer IRQ setup and guest code. Shared `test_args`, `vcpus`, and `vcpu_shared_data` are synchronized into the guest by the architecture implementation.

## Risks
Thread migration is inherently timing-sensitive; `ESRCH` is tolerated because a vCPU thread may finish while being migrated. Any unexpected guest exit is treated as failure. The command-line `-o counter_offset` is only meaningful for architectures that implement the option, currently described as aarch64-only.

## Test/build signals
Runtime pass produces per-vCPU `PASS(vCPU-n)` messages and no guest assertions. Build success requires the split architecture object to resolve `test_vm_create()` and `test_vm_cleanup()`.
