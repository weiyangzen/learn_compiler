# Research: sources/linux/tools/perf/util/dso.c

## Purpose
This file implements the core lifecycle, identity, path resolution, file descriptor caching, data caching, build-id handling, kernel-module handling, and code-reading behavior for perf `struct dso` objects.

## Important APIs/data structures
- Constructors/destructors and references: `dso__new_id()`, `dso__new()`, `dso__get()`, `dso__put()`, `dso__delete()`.
- Identity and naming: `dso_id__cmp()`, `dso__cmp_id()`, `__dso__improve_id()`, `dso__set_long_name()`, `dso__set_short_name()`.
- Binary path/type helpers: `dso__read_binary_type_filename()`, `dso__symtab_origin()`, `dso__is_object_file()`, `dso__set_module_info()`, `is_kernel_module()`.
- Data access: `dso__data_get_fd()`, `dso__data_put_fd()`, `dso__data_close()`, `dso__data_size()`, `dso__data_read_offset()`, `dso__data_read_addr()`, and cache write helpers.
- ELF metadata: `dso__read_e_machine()`, `dso__e_machine()`, `dso__swap_init()`.
- Symbol/code helpers: `dso__read_symbol()`, `dso__debuginfo()`, `dso__type()`, build-id setters/readers, and kernel map helpers.

## Control flow
New DSOs initialize names, IDs, symbol trees, data cache state, binary types, locks, and refcounts. File access resolves a filename from the current binary type, symfs/root directory, namespace, build-id cache, debug-link paths, or kernel-module decompression. The global open-DSO list caches file descriptors under `_dso__data_open_lock` and closes the least-recent open DSO when half of `RLIMIT_NOFILE` is exceeded. Data reads populate 4 KiB cache nodes in an rb-tree and then serve reads from the cache. DSO deletion tears down inline/source/symbol trees, data fds, auxtrace cache, cached file chunks, debuginfo helpers, namespace refs, and locks.

## Dependencies
This implementation depends on perf symbols, maps, machines, namespaces, build IDs, srcline/debuginfo, auxtrace, compression helpers, libdw cleanup, optional libbpf, ELF headers, sysfs/procfs path helpers, and Linux rbtrees/lists/refcounting. It uses OS facilities such as `open`, `pread`, `fstat`, `getrlimit`, `mkstemp`, and namespace entry/exit.

## Integration points
`dsos.c` owns collections of `struct dso` and relies on DSO naming/ID comparison and refcounts. Disassembly and dlfilter code use `dso__data_read_offset()` and `dso__read_symbol()` to obtain object bytes. Symbol loading uses binary type and build-id helpers to locate debug or object files. Machine code uses `machine__findnew_kernel()` and namespace-aware filename resolution for host, guest, and containerized paths.

## Risks
The data fd API intentionally returns with `_dso__data_open_lock` held and requires callers to pair successful `dso__data_get_fd()` with `dso__data_put_fd()`. Name mutation while a DSO is in a `dsos` collection must mark the collection unsorted under its write lock. Temporary decompressed kernel modules must be unlinked promptly. Cache writes update only the in-memory cache, not the backing file. Identity comparison treats `dso_id_empty` as matching everything, which is useful but can hide incomplete metadata. Snapshot inspection shows malformed-looking duplicate braces/fragments in this source, so build validation is a key risk reducer.

## Test/build signals
Tests should cover DSO creation/deletion, refcounting, long/short name ownership, ID improvement and comparison, build-id equality with trailing zeros, path generation for every `dso_binary_type`, namespace chroot fallback, compressed module handling, fd-cache limit eviction, paired get/put locking, cached reads across 4 KiB boundaries, cache writes, ELF machine/endian detection, BPF code paths with and without libbpf, and symbol byte reads through program headers.
