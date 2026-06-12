# Research: sources/linux/rust/kernel/drm/mod.rs

## Purpose

This file is the top-level module for Rust DRM subsystem abstractions. It declares DRM submodules and re-exports the primary public types for drivers.

## Important APIs/data structures

- Public modules: `device`, `driver`, `file`, `gem`, and `ioctl`.
- Re-exports: `Device`, `Driver`, `DriverInfo`, `Registration`, and `File`.
- `private::Sealed` is a crate-private sealing trait used by DRM internal traits and wrapper types.

## Control flow

There is no runtime control flow in this file. It establishes the module namespace and the public API surface for the rest of the DRM abstraction.

## Dependencies

The module depends on its submodules only. The sealing trait is used by types in `drm/file.rs`, `drm/gem/mod.rs`, and `drm/gem/shmem.rs` to prevent external implementations of internal extension traits.

## Integration points

Drivers import `kernel::drm::{Device, Driver, DriverInfo, Registration, File}` through these re-exports. The module also exposes `drm::ioctl` and `drm::gem` for IOCTL table declarations and GEM object selection.

## Risks

The main risk is API surface stability: re-export choices determine what downstream driver code can name directly. The sealing module should remain private; exposing it would weaken invariants around `IntoGEMObject` and allocation implementations.

## Test/build signals

Build signals are downstream imports compiling through `kernel::drm::*`, submodule visibility working under feature-gated GEM shmem builds, and no accidental public access to private sealing implementation details.
