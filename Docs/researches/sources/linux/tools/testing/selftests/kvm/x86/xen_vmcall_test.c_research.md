# Research: sources/linux/tools/testing/selftests/kvm/x86/xen_vmcall_test.c

## Purpose

This KVM selftest verifies userspace interception and emulation of Xen-style hypercalls on x86. It exercises three paths from a guest: a raw `vmcall`, a call through the Xen hypercall page configured by `KVM_XEN_HVM_CONFIG`, and a Hyper-V hypercall page call after Hyper-V CPUID/MSR setup. The test confirms that KVM exits to userspace with the expected Xen hypercall metadata and that userspace can feed a return value back to the guest.

## Important APIs/Data Structures

- `vm_create_with_one_vcpu()` creates a VM and vCPU running `guest_code`.
- `vcpu_set_hv_cpuid()` exposes Hyper-V CPUID leaves needed for the Hyper-V hypercall page path.
- `struct kvm_xen_hvm_config` carries `KVM_XEN_HVM_CONFIG_INTERCEPT_HCALL` and the Xen hypercall MSR number to `KVM_XEN_HVM_CONFIG`.
- `vm_userspace_mem_region_add()` and `virt_map()` install a two-page guest physical mapping at `HCALL_REGION_GPA`.
- `struct kvm_run.xen.u.hcall` exposes intercepted hypercall CPL, long mode state, input, six argument slots, and result.
- Guest-side `GUEST_ASSERT()` and `GUEST_DONE()` communicate test success/failure back through the selftest ucall path.

## Control Flow

The guest first executes `vmcall` directly with `INPUTVALUE` in `rax` and deterministic argument values in the standard register set. It expects userspace to return `RETVALUE` in `rax`. The guest then writes `XEN_HYPERCALL_MSR` to point at the test hypercall page and calls the Xen hypercall slot for `INPUTVALUE`, again expecting `RETVALUE`.

After that, the guest configures Hyper-V by writing `HV_GUEST_OS_ID_MSR` and enabling the Hyper-V hypercall page through `HV_HYPERCALL_MSR`. It calls the Hyper-V page with an intentionally misaligned input GPA and expects `HV_STATUS_INVALID_ALIGNMENT`, proving that normal Hyper-V hypercall handling still works alongside the Xen intercept setup.

The host requires `KVM_CAP_XEN_HVM` with `KVM_XEN_HVM_CONFIG_INTERCEPT_HCALL`, configures the VM, maps the hypercall pages, and repeatedly runs the vCPU. On each `KVM_EXIT_XEN`, it validates the intercepted hypercall fields and writes `RETVALUE` to `run->xen.u.hcall.result`. On `KVM_EXIT_IO`, it processes ucalls until `UCALL_DONE`.

## Dependencies

The file depends on KVM selftest helpers from `test_util.h`, `kvm_util.h`, `processor.h`, and `hyperv.h`. It requires x86 KVM support for Xen HVM hypercall interception and Hyper-V CPUID/MSR plumbing. It also depends on the kernel UAPI definitions for `KVM_CAP_XEN_HVM`, `KVM_XEN_HVM_CONFIG`, `KVM_EXIT_XEN`, and `KVM_EXIT_XEN_HCALL`.

## Integration Points

This test integrates with the KVM selftests x86 test binary set. Its main host-side contract is the KVM ioctl ABI for Xen HVM configuration and the `kvm_run` Xen exit layout. Its guest-side contract is the CPU register ABI for Xen hypercalls and Hyper-V hypercalls. The mapped hypercall region intentionally places the Xen page at `HCALL_REGION_GPA` and the Hyper-V page one page later to exercise both generated call stubs in one guest.

## Risks

The test is sensitive to exact register conventions, page alignment, and the assumed hypercall slot size of 32 bytes. If KVM changes Xen hypercall exit reporting or Hyper-V hypercall page behavior, failures may appear as guest assertions rather than simple host assertions. The test also skips entirely when the host lacks the required Xen HVM intercept capability, so coverage depends on the running kernel and virtualization backend.

## Test/Build Signals

A successful run reaches `UCALL_DONE` and frees the VM. Failure signals include `TEST_REQUIRE` skip for missing Xen intercept support, `TEST_ASSERT_EQ` failures on `KVM_EXIT_XEN` fields, `REPORT_GUEST_ASSERT()` for bad guest return values, and unexpected KVM exit reasons. It builds as an x86 KVM selftest and needs the KVM selftest harness and kernel headers available.
