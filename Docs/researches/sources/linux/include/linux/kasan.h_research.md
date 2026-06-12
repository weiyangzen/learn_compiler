# Research: sources/linux/include/linux/kasan.h

## Purpose
`kasan.h` is the main public KASAN integration header for memory allocators, vmalloc, module shadow memory, stack handling, mempools, and report/check helpers. It presents enabled implementations and no-op fallbacks behind one API.

## Important APIs and Data Structures
Important types and flags include `kasan_vmalloc_flags_t`, `KASAN_VMALLOC_*`, `struct kasan_cache`, early shadow page/table declarations, and tag constants from `kasan-tags.h`. Major APIs cover range poisoning/unpoisoning, page/slab/object lifecycle hooks, kmalloc/krealloc hooks, mempool poison/unpoison, `kasan_check_byte()`, stack unpoisoning, cache metadata operations, tag reset, reports, mode init functions, vmalloc shadow management, module shadow management, and non-canonical address hooks.

## Control Flow
Most wrappers test `kasan_enabled()` before calling `__kasan_*` runtime functions. When `CONFIG_KASAN` or a subfeature is disabled, the same APIs inline to no-ops or identity returns. Software KASAN uses shadow memory setup; tag modes use tag reset/report helpers. Vmalloc and module paths are selected by `CONFIG_KASAN_VMALLOC` and shadow-memory mode.

## Dependencies
The header depends on bug/kernel/static-key/types infrastructure, `kasan-enabled.h`, `kasan-tags.h`, architecture KASAN definitions, page-table types for software shadow modes, and allocator/vmalloc/task forward declarations.

## Integration Points
The slab allocator, page allocator, vmalloc, module loader, mempool users, task stack setup, and architecture initialization call these hooks. KASAN report paths integrate with compiler or hardware tag instrumentation.

## Risks
Allocator callers must preserve the ordering of unpoison, initialization, quarantine, and repoison hooks. Return values matter: some hooks indicate ownership transfer or unsafe frees. Mode-specific behavior differs, especially integrated initialization and tag preservation.

## Test/Build Signals
Build signals include generic, software-tags, hardware-tags, stack, vmalloc, module-shadow, and no-KASAN configurations. Runtime signals include KASAN selftests, slab/page/vmalloc use-after-free detection, mempool reuse checks, stack reports, and module allocation shadow coverage.
