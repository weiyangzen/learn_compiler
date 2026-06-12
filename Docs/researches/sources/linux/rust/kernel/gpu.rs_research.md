# Research: sources/linux/rust/kernel/gpu.rs

## Purpose
This file is the top-level namespace for Rust GPU subsystem abstractions.

## Important APIs and Data Structures
- The module declares `pub mod buddy` only when `CONFIG_GPU_BUDDY = "y"`.

## Control Flow
There is no runtime control flow. The file conditionally exposes the GPU buddy allocator module based on kernel configuration.

## Dependencies
It depends on the sibling `gpu/buddy.rs` module and the `CONFIG_GPU_BUDDY` build configuration symbol.

## Integration Points
GPU-related Rust drivers import `kernel::gpu::buddy` through this namespace when the kernel has GPU buddy support enabled.

## Risks
The only substantial risk is cfg visibility: users must gate code on the same configuration or avoid referencing `gpu::buddy` when it is unavailable.

## Test/Build Signals
Build signal is successful conditional module inclusion under `CONFIG_GPU_BUDDY = "y"` and omission otherwise.
