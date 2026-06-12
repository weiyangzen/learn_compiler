# Research: sources/linux/kernel/bpf/map_in_map.h

## Purpose
This header declares the shared map-in-map helper interface used by outer BPF map implementations. It centralizes prototypes for metadata allocation, metadata release, fd-to-map conversion, pointer release, and syscall-visible lookup conversion.

## Important APIs/Data Structures
The header forward declares `struct file` and `struct bpf_map`, includes `<linux/types.h>`, and declares `bpf_map_meta_alloc()`, `bpf_map_meta_free()`, `bpf_map_fd_get_ptr()`, `bpf_map_fd_put_ptr()`, and `bpf_map_fd_sys_lookup_elem()`.

## Control Flow
There is no runtime control flow in the header. Its declarations define the expected flow for implementation users: allocate inner metadata at outer-map creation, validate user fds during updates, release stored inner maps during deletion/free, and translate stored pointers into map IDs during fd-based lookup.

## Dependencies
The header depends only on Linux basic types and the definitions supplied by including C files for `struct bpf_map` and `struct file`. It is paired with `map_in_map.c`.

## Integration Points
Outer map implementations include this header to reuse the common inner-map validation and lifetime logic. The split keeps map-specific code from duplicating BTF metadata comparison and deferred reference release rules.

## Risks
The header itself is small, but changing any prototype affects all map-in-map users. The `need_defer` argument on `bpf_map_fd_put_ptr()` is semantically important because callers decide whether an inner map might still be reachable from BPF program execution.

## Test/Build Signals
Build failures will show up in map-in-map users if declarations drift from definitions. Functional test signals come from map-in-map syscall and verifier tests that include the C implementation through this interface.
