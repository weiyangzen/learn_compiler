# Research: sources/linux/kernel/time/namespace_internal.h

## Purpose
`namespace_internal.h` is the local internal header shared by time namespace implementation files. It declares the offset serialization lock and abstracts optional VDSO VVAR page allocation/free operations behind `CONFIG_TIME_NS_VDSO`.

## Important APIs/Data Structures
The header forward-declares `struct time_namespace`, declares `extern struct mutex timens_offset_lock`, and provides prototypes for `timens_vdso_alloc_vvar_page()` and `timens_vdso_free_vvar_page()` when time namespace VDSO support is enabled. When disabled, it supplies no-op inline implementations returning success for allocation and doing nothing for free.

## Control Flow
There is no runtime control flow in the header beyond compile-time selection. Callers can invoke the VDSO allocation/free helpers unconditionally from namespace lifecycle code. The preprocessor chooses either real functions from `namespace_vdso.c` or local stubs.

## Dependencies
The header depends only on `linux/mutex.h` and the definition of `CONFIG_TIME_NS_VDSO`. It intentionally avoids pulling in full time namespace definitions by using a forward declaration.

## Integration Points
`namespace.c` includes this header to use `timens_offset_lock` and to allocate/free namespace VVAR pages during clone/free. `namespace_vdso.c` includes it to share the lock and provide the concrete VDSO helpers. This keeps the optional VDSO feature isolated from the core namespace lifecycle.

## Risks
The no-op allocation stub means core namespace code must not assume `ns->vvar_page` exists unless `CONFIG_TIME_NS_VDSO` is enabled. The lock declaration creates a shared synchronization contract; adding offset writers or namespace-entry code without taking `timens_offset_lock` could break frozen-offset consistency.

## Test/Build Signals
The key build signal is successful compilation with both `CONFIG_TIME_NS_VDSO=y` and disabled. With VDSO disabled, namespace creation should still succeed because allocation returns `0`; with VDSO enabled, allocation failures propagate through `clone_time_ns()`.
