# Research: sources/linux/tools/testing/selftests/kvm/arm64/vgic_init.c

## Purpose
This selftest validates KVM VGIC device creation, address configuration, redistributor region handling, ITS placement, GICR_TYPER reporting, GIC sysreg access, and initialization ordering for GICv2 and GICv3.

## Important APIs/Data Structures
- `struct vm_gic` groups a `struct kvm_vm *`, VGIC device fd, and device type.
- `struct vgic_region_attr` describes address attribute, size, and alignment for distributor, redistributor, and GICv2 CPU-interface regions.
- `REG_OFFSET(vcpu, offset)` formats per-vCPU redistributor register attributes.
- `struct sr_def` and `sysregs_el1[]`/`sysregs_el2[]` enumerate VGIC CPU sysregs tested through `KVM_DEV_ARM_VGIC_GRP_CPU_SYSREGS`.

## Control Flow
`main()` disables the default VGIC, computes the IPA limit from the default guest mode, probes GICv3 and GICv2 device creation, and runs version-specific tests. Shared tests cover invalid device attributes, misaligned and out-of-range addresses, duplicate devices, distributor/redistributor overlap, and first-run failure. GICv3 tests cover the newer multiple-redist-region API, region readback, missing redistributor capacity, GICR_TYPER last-bit placement, legacy redist IPA range checking, ITS address validation, `GICD_TYPER2.nASSGIcap`, and CPU sysreg get/set behavior.

## Dependencies
The file depends on arm64 GICv3 constants from `arm64/gic_v3.h` and local `gic_v3.h`, KVM selftest VM/vCPU helpers, `vgic.h` device helpers, and processor exception/sysreg definitions. It uses `vm_guest_mode_params[VM_MODE_DEFAULT].pa_bits` to derive `max_phys_size`.

## Integration Points
Primary integration is via `kvm_create_device()`, `__kvm_test_create_device()`, `kvm_device_attr_set/get()`, and `__kvm_has_device_attr()`. It also integrates with vCPU execution because some layout errors are intentionally detected only on first `KVM_RUN`.

## Risks
VGIC layout tests rely on precise errno behavior (`EINVAL`, `E2BIG`, `EEXIST`, `ENOENT`, `ENXIO`, `EBUSY`). Address constants and redistributor sizing assumptions must stay aligned with KVM's UAPI. Sysreg accessibility depends on implemented priority bits and optional EL2 support, so the file contains skip-style logic for AP registers and EL2 arrays.

## Test/Build Signals
If neither GICv2 nor GICv3 can be created, the test exits `KSFT_SKIP`. Passing signals are successful completion of all subtests and expected `errno` values on negative cases. Build requires arm64 VGIC UAPI constants and selftest VGIC helpers.
