# Research: sources/linux/drivers/gpu/drm/nova/nova.rs

## Purpose
Defines the top-level Nova Rust kernel module and registers the auxiliary DRM driver.

## Important APIs and Data Structures
- Rust items: `driver`, `file`, `gem`.
- Rust functions/methods: the Rust functions in this file.
- IOCTL or UAPI touchpoints visible here: none in this file.

## Control Flow
- The module file declares submodules and invokes the Rust kernel auxiliary-driver registration macro.
- Runtime entry is delegated to the `NovaDriver` implementation named in the module macro.

## Dependencies
- Uses Rust-for-Linux kernel APIs visible in the imports, especially DRM, GEM, auxiliary-device, PCI, allocation, and `uapi` bindings where present.

## Integration Points
- Integrates with the Rust DRM subsystem as an auxiliary device driver for Nova/NVIDIA hardware.
- The driver publishes render-node ioctls and GEM object handling through Rust-for-Linux DRM abstractions.

## Risks
- The Rust driver is still a thin DRM/GEM surface; ioctl validation, object lifetime, and parent PCI conversion are the main correctness risks visible here.
- UAPI values and object handles must stay synchronized with the kernel DRM wrappers, because callers observe these ioctls directly.

## Test and Build Signals
- Build signal is successful Rust DRM module compilation and resolution of `kernel::drm`, `uapi`, auxiliary-device, and GEM APIs.
- Runtime smoke signals are auxiliary probe success, DRM device registration, valid `NOVA_GETPARAM`, and GEM create/info ioctl round-trips.
