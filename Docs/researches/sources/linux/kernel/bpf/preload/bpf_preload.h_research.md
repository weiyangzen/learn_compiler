# Research: sources/linux/kernel/bpf/preload/bpf_preload.h

## Purpose
This header defines the small registration interface used by the BPF preload module to publish preloaded BPF links to the rest of the kernel.

## Important APIs/Data Structures
`struct bpf_preload_info` carries a link name and a `struct bpf_link *`. `struct bpf_preload_ops` carries a `preload` callback and module owner. The header declares global `bpf_preload_ops` and defines `BPF_PRELOAD_LINKS` as 2.

## Control Flow
There is no direct control flow in the header. The contract is that the preload module installs `bpf_preload_ops`, and callers can invoke its `preload()` method to receive two named BPF links.

## Dependencies
The header depends on `struct bpf_link` and `struct module` being available to C files that include it.

## Integration Points
`bpf_preload_kern.c` fills this interface with links named `maps.debug` and `progs.debug`. Other BPF filesystem or preload management code can consume `bpf_preload_ops`.

## Risks
`BPF_PRELOAD_LINKS` must stay consistent with the number of links written by the implementation. The fixed `link_name[16]` requires names to remain short and safely copied.

## Test/Build Signals
Build signals include matching definition of `bpf_preload_ops` and module compilation. Runtime tests should verify two valid links are published and cleared on module exit.
