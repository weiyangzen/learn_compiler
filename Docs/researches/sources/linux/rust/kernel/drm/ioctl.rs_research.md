# Research: sources/linux/rust/kernel/drm/ioctl.rs

## Purpose

This file provides DRM ioctl number helpers, ioctl flag constants, the ioctl descriptor alias, and the macro used by Rust DRM drivers to declare their ioctl table.

## Important APIs/data structures

- `IO`, `IOR<T>`, `IOW<T>`, and `IOWR<T>` construct DRM ioctl command numbers using `DRM_IOCTL_BASE`.
- `DrmIoctlDescriptor` aliases `bindings::drm_ioctl_desc`.
- Flag constants `AUTH`, `MASTER`, `ROOT_ONLY`, and `RENDER_ALLOW` mirror DRM ioctl permission flags.
- `internal` re-exports raw DRM C types for macro expansion.
- `declare_drm_ioctls!` builds a static ioctl descriptor slice and per-command C trampoline functions.

## Control flow

The macro accepts entries of `(command, uapi_struct, flags, callback)`. In a const block, it verifies that commands are contiguous from `DRM_COMMAND_BASE` and that each UAPI struct size matches the encoded ioctl size. It then emits a descriptor array whose function pointer is an `unsafe extern "C"` trampoline.

Each trampoline converts raw DRM device and file pointers into typed Rust wrappers, casts the ioctl data pointer to the specified UAPI struct, calls the user's Rust callback, and converts `Result<u32>` into a C integer return code with range checking.

## Dependencies

The file depends on generic `ioctl` helpers, `uapi` DRM constants and structs, DRM `Device` and `File` wrappers, `bindings::drm_ioctl_desc`, and `CStr` construction helpers in macro expansion.

## Integration points

`drm::Driver::IOCTLS` is expected to be declared with this macro. `drm/device.rs` installs the resulting descriptor slice and count into the DRM driver vtable. Driver callbacks receive typed `&drm::Device<Self>`, `&mut uapi::<struct>`, and `&drm::File<Self::File>`.

## Risks

The macro contains a FIXME: the type system does not currently enforce that the raw device/file passed by DRM core match the driver type for which the ioctl table was declared. The data cast relies on compile-time `_IOC_SIZE` equality and on UAPI structs accepting all bit patterns. Return values larger than `c_int` are mapped to `ERANGE`. The contiguous-command assertion means tables with gaps will fail to compile.

## Test/build signals

Signals include macro expansion for ordered ioctl lists, compile failure for gaps or size mismatches, callback errors becoming negative errno, large success values becoming `ERANGE`, and runtime ioctls receiving the expected typed device/file/data arguments.
