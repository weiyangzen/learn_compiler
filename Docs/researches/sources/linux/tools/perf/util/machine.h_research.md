# Research: sources/linux/tools/perf/util/machine.h

## Purpose
`machine.h` declares perf's machine abstraction: one host or guest address space with its threads, DSOs, kernel maps, environment, and event-processing operations. It is the public contract used by perf tools to create machines, feed perf records, resolve addresses, and iterate over machine-owned objects.

## Important APIs/Data Structures
- `struct machine` stores identity, root path, mmap/kallsyms names, `threads`, `dsos`, kernel `maps`, vmlinux map, environment, current TID table, kernel text ranges, and guest linkage.
- `struct machines` embeds the host machine and an rb-tree of guests.
- `HOST_KERNEL_ID` and `DEFAULT_GUEST_KERNEL_ID` distinguish host and default guest identities.
- Event handlers cover COMM, MMAP/MMAP2, FORK, EXIT, NAMESPACES, CGROUP, LOST, AUX, SWITCH, KSYMBOL, TEXT_POKE, and generic dispatch.
- Address-resolution APIs include `machine__find_kernel_symbol()`, `machine__resolve()`, `sample__resolve_mem()`, `sample__resolve_bstack()`, and callchain resolution.
- Kernel-map APIs create, load, destroy, and iterate kernel maps and DSOs.

## Control Flow
The header models two layers. A `machine` handles events and resolution for one address space. A `machines` container routes host and guest requests, creates guests on demand, and applies shared settings such as `id_hdr_size` and `comm_exec`.

Inline helpers expose the main kernel map, kernel map set, host/default-guest predicates, and kernel IP classification through lazily initialized `kernel_start`.

## Dependencies
- Includes `maps.h`, `dsos.h`, `rwsem.h`, and `threads.h`.
- Forward-declares event, sample, branch, DSO, thread, target, symbol, and callchain types used by the implementation.
- Depends on Linux rb-tree types and POSIX `pid_t`.

## Integration Points
- Central include for perf event decoding, reporting, annotation, memory analysis, lock contention, and traceevent symbol resolution.
- Exposes callbacks for iterating DSOs, kernel maps, and threads, which lets other subsystems avoid direct access to internal rb-trees or arrays.
- Provides `machine__resolve_kernel_addr()` for libtraceevent function resolver setup.

## Risks
- The structure is broad and many fields are manipulated by implementation code directly, so changes can ripple across perf utilities.
- Inline helpers assume `machine->env`, `machine->kmaps`, and `machine->vmlinux_map` are initialized before resolution paths use them.
- Kernel text range caching in `struct machine` uses zero/one sentinel values that consumers must preserve.

## Test/Build Signals
- Header build coverage should include users that only need forward declarations and users that instantiate `struct machine`.
- Tests should validate host/guest lookup, event dispatch declarations, kernel map lifecycle, and iterator callback contracts.
