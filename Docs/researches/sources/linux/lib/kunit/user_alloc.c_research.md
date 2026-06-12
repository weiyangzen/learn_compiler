# Research: sources/linux/lib/kunit/user_alloc.c

## Purpose
This file provides KUnit helpers for tests that need a userspace-like memory map from kernel test threads.

## Important APIs/Data Structures
- `struct kunit_vm_mmap_resource` stores the mapped address and size for cleanup bookkeeping.
- `struct kunit_vm_mmap_params` mirrors `vm_mmap()` arguments.
- `kunit_attach_mm()` gives a kthread an `mm_struct` when it lacks one.
- `kunit_vm_mmap()` creates a KUnit-managed mapping via a resource initializer.

## Control Flow
- `kunit_attach_mm()` returns if `current->mm` exists, rejects non-MMU configurations, allocates an mm, sets `task_size`, picks an mmap layout, and attaches it with `kthread_use_mm()`.
- Resource init ensures an mm exists, calls `vm_mmap()`, stores address/size in allocated resource data, and unmaps on partial failure.
- Resource free intentionally only frees bookkeeping because the monitored test mm has already been torn down by cleanup time.
- The public wrapper returns mapped address on success or zero on failure.

## Dependencies
- Includes KUnit resource/test headers, kthread helpers, and Linux mm APIs.
- Imports the `EXPORTED_FOR_KUNIT_TESTING` namespace for memory-management helpers.

## Integration Points
- Used by KUnit tests for code paths that require user virtual memory rather than kernel buffers.
- Integrates mm lifetime with KUnit resource lifetime, but cleanup relies on process teardown rather than explicit `vm_munmap()`.

## Risks
- `vm_mmap()` can return encoded errors in some kernel patterns, so callers must treat zero-only failure semantics carefully as implemented here.
- Attaching an mm to a kthread is MMU-specific and changes task context assumptions.
- The free callback does not unmap because of lifecycle ordering; changing monitor/test process cleanup could make this stale.

## Test/Build Signals
- Build signal: compiles only when referenced mm symbols and namespace imports are available.
- Runtime signal: KUnit tests using `kunit_vm_mmap()` receive nonzero addresses and no leftover resource warnings.
