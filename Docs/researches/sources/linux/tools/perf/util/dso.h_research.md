# Research: sources/linux/tools/perf/util/dso.h

## Purpose
This header defines perf's DSO object model: binary/source type enums, persistent identity metadata, cached file data, symbol/source trees, reference-managed `struct dso`, and the public internal API for DSO naming, loading, data IO, and metadata.

## Important APIs/data structures
- `enum dso_binary_type` enumerates possible symbol/object sources: kallsyms, vmlinux, build-id cache, debug files, system DSOs, kernel modules, kcore, BPF images, and not-found state.
- `struct dso_id` captures mmap/device/inode/build-id identity.
- `struct dso_data` stores cached fd, rb-tree data cache, status, file size, and unwind-related offsets.
- `struct dso` stores locks, owning `dsos`, symbol/source/type trees, names, namespace, auxtrace cache, BPF metadata, data cache, identity, type flags, load state, and refcount.
- Inline accessors wrap most fields through `RC_CHK_ACCESS`.
- Public APIs cover construction, reference management, names, build IDs, binary path resolution, kernel module parsing, data fd and cached IO, ELF machine detection, map/kernel helpers, diagnostics, perf JIT map detection, debuginfo, and symbol byte reads.

## Control flow
Callers create or find a DSO, set binary/symtab/kernel/module/build-id metadata as symbol loading discovers facts, use data APIs to open/read/cache backing bytes, and finally release references with `dso__put()`. Inline helpers centralize field access and flag mutation. Data fd acquisition follows a get/use/put pattern where successful get holds the global data-open lock until put.

## Dependencies
The header depends on Linux refcount/types/rbtree/bitops, perf build-id, debuginfo, mutex, and rc-check infrastructure. It forward-declares `machine`, `map`, and `perf_env`, while APIs also rely on symbols, namespaces, maps, and compression support provided by implementation files.

## Integration points
This is a central contract for perf symbolization, annotation, disassembly, auxtrace, BPF, and PMU/filter code. `dsos.h` collections store `struct dso *`; `disasm.c` and `dlfilter.c` read object bytes through DSO APIs; symbol loaders populate the symbol rb-tree; namespace code uses `dso__nsinfo()` and filename helpers.

## Risks
Many fields have ownership flags (`short_name_allocated`, `long_name_allocated`) that must match allocation source. Several APIs require locking discipline, especially data fd get/put and name mutation while inside a DSO collection. The binary type enum ordering matters for compressed kernel-module handling in implementation code. `DSO__SWAP` asserts that swap state is initialized, so ELF readers must call initialization paths before swapped field access.

## Test/build signals
Compile signals include builds with and without libunwind, libdw, and libbpf support. API tests should cover accessor behavior, enum-dependent helpers (`dso__is_vmlinux()`, `dso__is_kcore()`, `dso__is_kallsyms()`), DSO data get/put pairing, binary filename generation, kernel module parsing, build-id handling, and cleanup of every owned pointer/cache/tree.
