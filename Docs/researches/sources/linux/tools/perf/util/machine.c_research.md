# Research: sources/linux/tools/perf/util/machine.c

## Purpose
`machine.c` is the central perf model for a host or guest execution environment. It owns machine lifetime, guest registration, thread lookup, DSO management, kernel/module maps, perf event ingestion, memory and branch resolution, callchain construction, current CPU-to-TID tracking, and kernel symbol resolver callbacks.

## Important APIs/Data Structures
- `machine__init()`, `machine__exit()`, `machine__new_host()`, `machine__new_live()`, and `machine__new_kallsyms()` construct and destroy machine instances.
- `machines__init/add/find/findnew/find_guest/exit()` manage the host machine plus an rb-tree of guest machines.
- `machine__process_*_event()` handlers ingest COMM, MMAP, MMAP2, FORK, EXIT, NAMESPACES, CGROUP, LOST, AUX, SWITCH, KSYMBOL, BPF, TEXT_POKE, and AUX_OUTPUT_HW_ID events.
- `machine__create_kernel_maps()`, `machine__load_kallsyms()`, `machine__load_vmlinux_path()`, and module helpers synthesize and load kernel address maps.
- `sample__resolve_mem()` and `sample__resolve_bstack()` convert raw sample memory/branch data into map-symbol objects.
- `__thread__resolve_callchain()` builds callchain cursors from sampled callchains, LBR branch stacks, and DWARF unwinding.

## Control Flow
Initialization creates kernel maps, DSO storage, thread storage, root path, and an mmap name based on host/default-guest/guest identity. Guest machines are inserted into `machines->guests`; host state is embedded directly.

Event processing dispatches by record type in `machine__process_event()`. User MMAP/MMAP2 events create `map` objects and insert them into a thread's maps. Kernel MMAPs update the vmlinux map, create module maps, or add extra kernel maps. FORK creates/replaces child threads and optionally clones parent maps; EXIT removes or marks threads exited; COMM and NAMESPACES update thread metadata.

Kernel map creation finds or creates the kernel DSO, creates the main vmlinux map, parses modules when configured, locates the running kernel start from kallsyms, updates map bounds, adds architecture extra maps, and fixes unresolved map ends.

Callchain resolution resets the cursor, orders sampled frames and unwound frames according to caller/callee settings, resolves each IP through thread maps, appends inline frames and source lines when available, and handles branch-stack/LBR stitching for callstack browsing.

## Dependencies
- Deeply depends on perf utilities: `map`, `maps`, `map_symbol`, `thread`, `threads`, `dso`, `dsos`, `event`, `evsel`, `branch`, `mem-events`, `mem-info`, `symbol`, `srcline`, `unwind`, `vdso`, `cgroup`, and environment helpers.
- Uses Linux rb-trees, hashing, kallsyms helpers, mman constants, zalloc, and directory traversal APIs.
- Optional behavior depends on architecture hooks and unwinder support.

## Integration Points
- `map.c` and `maps.c` supply all address interval storage and conversions.
- `mem-info.c` owns the memory-resolution object returned by `sample__resolve_mem()`.
- `lock-contention.c` uses `machine__find_kernel_symbol()` and `machine__is_lock_function()`.
- Traceevent integration uses `machine__resolve_kernel_addr()` as a function resolver.
- BPF and ksymbol event processing add or remove synthetic kernel DSOs/maps.

## Risks
- `machine__init()` currently returns `0` even after the `out:` error path, so callers rely on side effects and allocation checks; this is a notable maintenance hazard.
- Event streams can be out of order; code contains corrective paths but may still discard maps or decrement `parallelism` below expected bounds.
- Kernel map updates remove and reinsert maps, so reference ownership must be exact to avoid stale map pointers.
- Callchain resolution mixes sampled chains, LBRs, architecture skip logic, and unwinding; small ordering changes can affect report semantics.
- Guest map copying assumes specific KVM test behavior where guest code shares host virtual mappings.

## Test/Build Signals
- Unit and integration tests should replay perf.data event streams with COMM/MMAP/FORK/EXIT ordering variations.
- Kernel-symbol tests should cover kallsyms, vmlinux, modules, kcore, BPF images, OOL symbols, and text-poke cache writes.
- Callchain tests should cover caller/callee order, branch callstacks, LBR stitching, inline frames, hide-unresolved mode, and DWARF unwind availability.
- Build coverage should include host-only, guest, libunwind/libdw, BPF event, and architecture hook combinations.
