# Research: sources/linux/rust/kernel/drm/file.rs

## Purpose

This file wraps DRM per-open file state. It lets a Rust DRM driver create pinned per-client data when a DRM node is opened and drop that data when the file is closed.

## Important APIs/data structures

- `DriverFile` is implemented by driver-specific file/client state types.
- `DriverFile::Driver` links the file type to its parent `drm::Driver`.
- `DriverFile::open` creates pinned per-file state for a `drm::Device`.
- `File<T>` is a transparent wrapper around `bindings::drm_file` with a marker for `T`.
- `File::inner` returns `Pin<&T>` from `drm_file.driver_priv`.
- `open_callback` and `postclose_callback` are installed in the DRM driver vtable.

## Control flow

When the DRM core opens a file, `open_callback` converts the raw DRM device to `drm::Device<T::Driver>`, wraps the raw `drm_file`, calls `T::open`, and stores the returned pinned `KBox<T>` in `driver_priv`. On post-close, the callback reconstructs the `KBox<T>` from `driver_priv` and drops it.

IOCTL handlers use `File::from_raw` to recover the typed wrapper and can call `inner()` to access driver client state.

## Dependencies

The file depends on `bindings::drm_file`, `drm::Device`, `drm::Driver`, `KBox`, `Pin`, `Opaque`, and the DRM vtable wiring in `drm/device.rs`.

## Integration points

`drm/device.rs` installs `open_callback` and `postclose_callback` into its `drm_driver` vtable. `drm/ioctl.rs` macro-generated handlers use `drm::File::from_raw` to pass typed file state to driver IOCTL callbacks. `drm/gem` uses file wrappers for GEM handle open/close and lookup helpers.

## Risks

`driver_priv` must be initialized exactly once on successful open and reclaimed exactly once on postclose. `Pin::into_inner_unchecked` is used when leaking the box, so the code relies on never moving the allocation after storing it. `from_raw` is unsafe because the raw file must have been opened through the same `T::open`; mismatched driver file types would make `inner()` invalid.

## Test/build signals

Signals include successful open storing driver private state, open failure returning errno without setting state, postclose dropping state, IOCTL paths obtaining the same file type, and multiple client opens getting independent allocations.
