# Research: sources/linux/tools/testing/selftests/kvm/x86/userspace_msr_exit_test.c

## Purpose
This selftest validates userspace MSR exits and MSR filtering. It covers allow and deny filter modes, unknown MSRs, userspace-supplied errors, forced-emulation-prefixed MSR instructions, dynamic permission bitmap changes, and ioctl flag validation.

## Important APIs/Data Structures
The key structures are `struct kvm_msr_filter`, filter bitmaps, and `run->msr` for `KVM_EXIT_X86_RDMSR` and `KVM_EXIT_X86_WRMSR`. Capabilities include `KVM_CAP_X86_USER_SPACE_MSR` and `KVM_CAP_X86_MSR_FILTER`. Harness tests are declared with `KVM_ONE_VCPU_TEST`.

## Control Flow
Guest functions execute RDMSR/WRMSR sequences against known, kernel-known-but-invalid, and fabricated MSRs. Host handlers process exits by setting `run->msr.data` or `run->msr.error`. Separate tests run default-allow filtering, default-deny filtering, permission bitmap switching between FS/GS base, and validation loops over allowed capability/filter flags.

## Dependencies
The file depends on x86 MSR emulation, forced emulation prefix support for optional coverage, KVM test harness, and exception handlers that advance RIP on expected `#GP`.

## Integration Points
It integrates KVM MSR filtering, userspace exit reason flags (`FILTER`, `UNKNOWN`, `INVAL`), guest exception delivery, and host-side MSR emulation.

## Risks
Global counters such as `msr_reads` and `msr_writes` assume harness isolation. The forced-emulation path only runs when the module parameter enables it, so normal runs print a reminder instead of failing.

## Test/Build Signals
Passing tests see expected RDMSR/WRMSR exits, expected guest `#GP` counts, exact userspace MSR read/write counts, and proper `EINVAL` behavior for invalid flags.
