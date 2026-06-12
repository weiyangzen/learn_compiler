# Research: sources/linux/tools/testing/selftests/kvm/system_counter_offset_test.c

## Purpose
This x86-only selftest verifies that userspace can adjust the guest-visible system counter through KVM's TSC offset device attribute and that guest reads fall within the host-computed expected interval.

## Important APIs/data structures
`struct test_case` currently contains one field, `tsc_offset`, and `test_cases[]` covers zero, positive 180 seconds, and negative 180 seconds expressed in nanoseconds. x86 helpers use `KVM_VCPU_TSC_CTRL`, `KVM_VCPU_TSC_OFFSET`, `rdtsc()`, and `vcpu_device_attr_set()`.

## Control flow
The guest iterates over the test cases and sends `GUEST_SYNC_ARGS()` with its `rdtsc()` value. For each case, the host sets the vCPU TSC offset, samples `host_read_guest_system_counter()` before and after `KVM_RUN`, and verifies the guest-observed value is inside that range. Abort ucalls are reported through `REPORT_GUEST_ASSERT()`.

## Dependencies
The file is compiled only for x86_64; other architectures hit a preprocessor error. It depends on KVM device attributes for TSC offset, KVM selftest ucall helpers, and TSC availability.

## Integration points
The test is a narrow UAPI validation for the vCPU TSC control device attribute. It compares guest `rdtsc()` against host `rdtsc() + offset`, so it integrates guest execution timing with host-side device-attribute setup.

## Risks
`check_preconditions()` uses `__TEST_REQUIRE(!__vcpu_has_device_attr(...))` despite the skip message saying the attribute is unsupported when skipping; this polarity should be verified against the helper's return convention. Large offsets are treated as raw unsigned `u64` values, so negative offsets rely on two's-complement wrap behavior.

## Test/build signals
A passing run prints each observed system counter and expected range. There is no explicit kselftest plan. Build is intentionally unsupported outside `__x86_64__`.
