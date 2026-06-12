# Research: sources/linux/drivers/gpu/drm/nova/file.rs

## Purpose
Implements Nova per-file state and ioctl handlers for get-param, GEM creation, and GEM information queries.

## Important APIs and Data Structures
- Rust items: `File`.
- Rust functions/methods: `open`, `get_param`, `gem_create`, `gem_info`.
- IOCTL or UAPI touchpoints visible here: none in this file.

## Control Flow
- File open allocates empty per-file state; ioctl handlers then run with a DRM device and file reference supplied by the DRM core.
- `get_param()` converts the auxiliary parent to a PCI device, `gem_create()` allocates and handles a GEM object, and `gem_info()` looks up a handle before returning its size.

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
