# Research: sources/linux/kernel/bpf/preload/bpf_preload_kern.c

## Purpose
This file implements the BPF preload kernel module. It opens, loads, and attaches embedded iterator BPF programs, converts their link fds into kernel `struct bpf_link *` references, and publishes them as named preload links for bpffs introspection.

## Important APIs/Data Structures
Important globals are `maps_link`, `progs_link`, and `skel`. `preload()` fills `struct bpf_preload_info` entries named `maps.debug` and `progs.debug`. `ops` is the module's `struct bpf_preload_ops`. `load_skel()`, `load()`, `fini()`, and `free_links_and_skel()` manage module lifecycle.

## Control Flow
At late init, `load()` calls `load_skel()`. The skeleton is opened, loaded, and attached. The generated link fds are converted to `bpf_link` references with `bpf_link_get_from_fd()`, then the fds are closed and zeroed so skeleton destruction does not close standard descriptors. If any step fails, links and skeleton are freed. On success, `bpf_preload_ops` points to the module ops. Module exit clears `bpf_preload_ops` and releases links and skeleton.

## Dependencies
The file depends on generated endian-specific lightweight skeleton headers, BPF link APIs, module infrastructure, `bpf_preload.h`, and `BPF_INTERNAL` namespace imports.

## Integration Points
The preload module exposes bpffs debug links for maps and programs. The selected skeleton header is chosen by compile-time byte order and embeds the iterator programs built from `iterators.bpf.c`.

## Risks
Failure handling must release partially acquired links and skeleton state. The fd-zeroing is important because the module can load in init context and must not let skeleton cleanup close stdin/stdout/stderr. The global `bpf_preload_ops` must not point at module storage after exit.

## Test/Build Signals
Build signals include generated skeleton header availability for both endian modes and module linkage with BPF internal symbols. Runtime signals include successful module load, valid `maps.debug` and `progs.debug` preload links, clean unload, and no leaked link references on load failure.
