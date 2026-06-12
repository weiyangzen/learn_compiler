# Research: sources/linux/tools/testing/selftests/kvm/include/kvm_test_harness.h

## Purpose
Adds small KVM-specific fixture macros on top of `kselftest_harness.h` for one-vCPU tests.

## Important APIs/data structures
`KVM_ONE_VCPU_TEST_SUITE(name)` defines a fixture containing `struct kvm_vcpu *vcpu`, setup that creates one VM/vCPU, and teardown that frees the VM. `KVM_ONE_VCPU_TEST(suite, test, guestcode)` binds guest entry code and calls a typed helper body.

## Control flow
The harness setup creates the VM before each test, the test macro sets the guest entry point, and teardown releases the VM afterward.

## Dependencies
Includes `kselftest_harness.h`; relies on `vm_create_with_one_vcpu()`, `vcpu_arch_set_entry_point()`, and `kvm_vm_free()` from KVM utilities.

## Integration points
Reduces boilerplate in selftests that need exactly one runnable guest vCPU.

## Risks
Passing `NULL` guest code in setup is intentional, but tests must set a valid entry before running the vCPU.

## Test/build signals
Expands into kselftest fixture symbols; failures usually appear as fixture setup assertions or unresolved KVM utility declarations.
