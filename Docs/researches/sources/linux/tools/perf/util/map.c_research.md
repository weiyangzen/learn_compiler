# Research: sources/linux/tools/perf/util/map.c

## Purpose
`map.c` implements reference-counted memory-to-DSO mapping objects. It creates maps from MMAP records or kernel/module DSOs, resolves symbol addresses, manages DSO ownership, prints map information, and converts addresses among memory, DSO-relative, and objdump coordinate systems.

## Important APIs/Data Structures
- `map__new()` creates user mappings from event filename, inode/build-id data, protection flags, namespace info, and thread context.
- `map__new2()` creates kernel/module/vmlinux-style maps from an existing DSO.
- `map__get()`, `map__put()`, and `map__delete()` manage refcounted map lifetime.
- `map__load()`, `map__find_symbol()`, and name-based symbol lookup load and query the associated DSO.
- `map__rip_2objdump()`, `map__objdump_2mem()`, and `map__objdump_2rip()` handle address coordinate conversion.
- `__map__is_kernel()`, `__map__is_kmodule()`, `__map__is_bpf_prog()`, `__map__is_bpf_image()`, and related helpers classify maps.

## Control Flow
`map__new()` allocates a map, classifies the filename as Android, anonymous, no-DSO, or VDSO, adjusts filename and namespace behavior, finds or creates the backing DSO through the machine, initializes the map range and DSO pointer, marks anonymous/non-DSO mappings as identity mappings, stores namespace info in the DSO, and fills a missing build ID from any matching header DSO.

`map__load()` lazily calls `dso__load()` and emits debug messages for missing files or missing symbols. Symbol lookup functions call `map__load()` first, then query the DSO symbol trees.

Address conversion functions inspect DSO properties such as `adjust_symbols`, relocatable status, kernel/user space, text offset, map pgoff, and map reloc to produce addresses suitable for objdump or memory lookup.

## Dependencies
- Uses `dso.h`, `symbol.h`, `srcline.h`, `thread.h`, `namespaces.h`, `vdso.h`, and global `symbol_conf`.
- Uses Linux string/zalloc helpers and mman constants.
- Kernel maps rely on `struct kmap` storage immediately after the refcounted `struct map`.

## Integration Points
- `maps.c` stores and searches maps and relies on map refcounts.
- `machine.c` creates kernel, module, VDSO, user, BPF, and OOL maps through this API.
- Annotation and source-line code use map address conversions before disassembling or locating source.

## Risks
- Filename rewriting for Android and anonymous executable maps depends on environment variables and namespace state.
- `map__new()` dereferences build-id data through `id`, so callers must provide a valid `struct dso_id`.
- Coordinate conversion is subtle for ET_EXEC, ET_DYN, ET_REL, kernel, kcore, and entry-trampoline cases.
- Anonymous non-executable maps are marked loaded to avoid warnings, which means symbol queries still return no symbol by design.

## Test/Build Signals
- Tests should cover map creation for regular files, VDSO, anonymous mappings, stacks/heaps, huge pages, Android library paths, and namespace-adjusted maps.
- Address conversion tests should include user ET_EXEC/ET_DYN, relocatable objects, kernel maps, kcore, and entry trampolines.
- Refcount tests should verify DSO ownership across clone, get, put, and delete paths.
