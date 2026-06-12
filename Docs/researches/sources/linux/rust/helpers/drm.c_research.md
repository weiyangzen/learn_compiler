# Research: sources/linux/rust/helpers/drm.c

## Purpose
This file provides Rust-callable C helper coverage for DRM GEM/shmem helpers. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps GEM object refcount, VMA node offset, and shmem object free/print/pin/unpin/sg/vmap/vunmap/mmap operations. Observed wrapper symbols include: rust_helper_drm_gem_object_get, rust_helper_drm_gem_object_put, rust_helper_drm_vma_node_offset_addr, rust_helper_drm_gem_shmem_object_free, rust_helper_drm_gem_shmem_object_print_info, rust_helper_drm_gem_shmem_object_pin, rust_helper_drm_gem_shmem_object_unpin, rust_helper_drm_gem_shmem_object_get_sg_table, rust_helper_drm_gem_shmem_object_vmap, rust_helper_drm_gem_shmem_object_vunmap, rust_helper_drm_gem_shmem_object_mmap. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
Supports Rust DRM abstractions that delegate object lifecycle and mmap details to C helpers. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: drm/drm_gem.h, drm/drm_gem_shmem_helper.h, drm/drm_vma_manager.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for DRM GEM/shmem helpers; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.
