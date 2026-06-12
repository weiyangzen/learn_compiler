# Research: sources/linux/tools/testing/selftests/kvm/arm64/vcpu_width_config.c

## Purpose
This arm64 selftest verifies that KVM accepts homogeneous EL1 execution width across vCPUs and rejects mixed 64-bit/32-bit EL1 vCPU configurations in a single VM.

## Important APIs/Data Structures
- `struct kvm_vcpu_init` carries target type and feature bits from `KVM_ARM_PREFERRED_TARGET`.
- `KVM_ARM_VCPU_EL1_32BIT` is the feature bit used to request 32-bit EL1.
- `add_init_2vcpus()` and `add_2vcpus_init_2vcpus()` model two ordering cases: create/init each vCPU sequentially or create both vCPUs before initialization.

## Control Flow
`main()` requires `KVM_CAP_ARM_EL1_32BIT`, obtains the preferred target, and copies it into two init structures. It tests two 64-bit vCPUs, two 32-bit vCPUs, then mixed 64-bit and 32-bit vCPUs. Each case is run with both helper orderings. Homogeneous configurations must return zero from `KVM_ARM_VCPU_INIT`; mixed-width configurations must return a nonzero error.

## Dependencies
The test uses KVM selftest VM creation and raw ioctl wrappers from `kvm_util.h` and arm64 setup definitions from `processor.h`. It uses `test_util.h` for `TEST_REQUIRE` and `TEST_ASSERT`.

## Integration Points
This file directly probes KVM's arm64 vCPU initialization ABI through `__vcpu_ioctl(vcpu, KVM_ARM_VCPU_INIT, init)`. It intentionally uses barebones VM/vCPU creation so the only relevant state is vCPU width negotiation.

## Risks
The test is skipped entirely on systems without 32-bit EL1 support, so it does not exercise the default 64-bit-only path there. It only checks that mixed width fails, not the exact `errno`, which is suitable for ABI behavior but less diagnostic if failure mode changes.

## Test/Build Signals
Success is the absence of `TEST_ASSERT` failures after six configuration attempts. Build requires arm64 KVM UAPI feature constants and the selftest helper library.
