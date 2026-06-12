# Research: sources/linux/virt/kvm/vfio.h

## Purpose

`vfio.h` provides the tiny internal KVM interface for registering and unregistering the VFIO bridge pseudo-device. It lets common KVM initialization call VFIO setup unconditionally while compiling to no-ops when `CONFIG_KVM_VFIO` is disabled.

## Important APIs/Data Structures

- `kvm_vfio_ops_init()` registers KVM VFIO device operations when VFIO support is enabled.
- `kvm_vfio_ops_exit()` unregisters those operations.
- Under `!CONFIG_KVM_VFIO`, inline stubs return success and do nothing.
- The include guard is `__KVM_VFIO_H`.

## Control Flow

Compile-time configuration selects either external function declarations or inline no-op implementations. `kvm_main.c` can call init and exit without local `#ifdef` blocks, and the selected implementation determines whether `KVM_DEV_TYPE_VFIO` is available.

## Dependencies

- Depends on `CONFIG_KVM_VFIO`.
- The enabled declarations are implemented by `sources/linux/virt/kvm/vfio.c`.
- The callers are in KVM common initialization and teardown.

## Integration Points

- `kvm_init()` calls `kvm_vfio_ops_init()`.
- `kvm_exit()` calls `kvm_vfio_ops_exit()`.
- VM ioctl `KVM_CREATE_DEVICE` reaches VFIO only if the VFIO implementation registered device ops for `KVM_DEV_TYPE_VFIO`.

## Risks

- Header and implementation must stay synchronized; otherwise common KVM init can fail to link under `CONFIG_KVM_VFIO`.
- Stub success means missing VFIO support is not detected by KVM initialization; userspace must rely on device creation or capability behavior.
- The header does not expose locking or lifetime details, so all correctness depends on the implementation honoring KVM device registration contracts.

## Test/Build Signals

- Build with `CONFIG_KVM_VFIO=y/m` should resolve the non-inline functions from `vfio.c`.
- Build with `CONFIG_KVM_VFIO=n` should compile KVM common code with the inline no-op stubs.
- Runtime signal: `KVM_CREATE_DEVICE` for `KVM_DEV_TYPE_VFIO` should succeed only when the ops were registered.
