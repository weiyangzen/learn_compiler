# Research: sources/linux/drivers/gpu/drm/nova/driver.rs

## Purpose
Implements the Rust Nova DRM auxiliary driver, DRM device registration, driver metadata, and ioctl table.

## Important APIs and Data Structures
- Rust items: `NovaDriver`, `NovaDevice`, `NovaData`, `INFO`, `NOVA_CORE_MODULE_NAME`, `AUXILIARY_NAME`.
- Rust functions/methods: `probe`.
- IOCTL or UAPI touchpoints visible here: `NOVA_CORE_MODULE_NAME/AUXILIARY_NAME`, `NOVA_GETPARAM/drm_nova_getparam`, `NOVA_GEM_CREATE/drm_nova_gem_create`, `NOVA_GEM_INFO/drm_nova_gem_info`.

## Control Flow
- `probe()` captures the auxiliary device, allocates a DRM device, registers it as foreign-owned, and returns the pinned driver state.
- The `drm::Driver` implementation binds file/object types and publishes the Nova ioctl table for get-param and GEM operations.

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
