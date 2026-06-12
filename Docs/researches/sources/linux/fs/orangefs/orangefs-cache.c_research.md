# Research: sources/linux/fs/orangefs/orangefs-cache.c

## Purpose
This file manages the slab cache for OrangeFS kernel operations and assigns unique tags to upcalls. It provides allocation, initialization, naming, and release helpers for `struct orangefs_kernel_op_s`.

## Important APIs and Data Structures
Public functions include `op_cache_initialize()`, `op_cache_finalize()`, `get_opname_string()`, `orangefs_new_tag()`, `op_alloc()`, and `op_release()`. Important state includes `op_cache`, `next_tag_value`, and `next_tag_value_lock`. The slab cache uses `kmem_cache_create_usercopy()` to permit copying the tag-through-upcall portion to userspace.

## Control Flow
Initialization creates the usercopy-safe operation slab and resets the tag counter to 100. `op_alloc()` zero-allocates an operation, initializes list, lock, completion, invalid default upcall/downcall state, state enum, tag, type, attempts, and current fsuid/fsgid in the upcall. `orangefs_new_tag()` increments the global counter under a spinlock and wraps zero back to 100. `get_opname_string()` maps known operation type constants to readable debug names. `op_release()` returns the operation to the slab.

## Dependencies
The file depends on `struct orangefs_kernel_op_s` from `orangefs-kernel.h`, operation type constants from the device protocol, slab APIs, spinlocks, completions, list heads, current credentials, and OrangeFS debug logging.

## Integration Points
Every OrangeFS operation issued by file, inode, dentry, directory, namei, sysfs, debugfs, and device code starts with `op_alloc()` and ends with `op_release()` or cancel-specific release. The request-device path uses tags to match daemon downcalls to in-progress operations.

## Risks
Tags are the correlation key between kernel and userspace; wraparound handling avoids zero but does not by itself prevent eventual reuse while an old operation is still in progress. The usercopy range must match what device reads expose. Missing `op_release()` paths would leak slab objects, while premature release would corrupt waiting operations.

## Test and Build Signals
Build requires slab usercopy support and OrangeFS operation definitions. Runtime signals include unique tags in debug output, successful request/downcall matching, clean module unload after `op_cache_finalize()`, and slab leak checks under error, cancellation, and daemon-restart paths.
