# Research: sources/linux/tools/lib/bpf/ringbuf.c

## Purpose
Provides libbpf user-space APIs for consuming kernel BPF ring buffers and producing samples into `BPF_MAP_TYPE_USER_RINGBUF` maps.

## Important APIs/Data Structures
`struct ring` tracks one kernel ring buffer mapping, callback, mask, and producer/consumer pages. `struct ring_buffer` multiplexes rings through epoll. `struct user_ring_buffer` maps user-ring producer state and an epoll wait fd. Public APIs include `ring_buffer__new`, `ring_buffer__add`, `ring_buffer__poll`, `ring_buffer__consume(_n)`, `ring__consume(_n)`, `user_ring_buffer__new`, `user_ring_buffer__reserve(_blocking)`, `user_ring_buffer__submit`, and `user_ring_buffer__discard`.

## Control Flow
Creation validates map type through `bpf_map_get_info_by_fd`, mmaps consumer and producer/data regions, and registers the map fd with epoll. Consumption loads positions with acquire semantics, reads sample headers, skips busy/discarded records, invokes the sample callback, and releases updated consumer position. User-ring reservation computes aligned total size, checks capacity, writes a busy header, advances producer position, then submit/discard clears busy and optionally sets discard.

## Dependencies
Uses `mmap`, `epoll`, `clock_gettime`, Linux BPF ringbuf header bits, memory barriers from `asm/barrier.h`, and libbpf error/log helpers.

## Integration Points
Backs libbpf ring buffer APIs used by applications receiving BPF events and feeding user-ring data to BPF programs.

## Risks
Memory ordering is critical. Incorrect map type, wraparound math, oversized rings, callback errors, or unbalanced submit/discard can stall streams. `ring_buffer__add` partial realloc failures can leave earlier arrays resized.

## Test/Build Signals
Tests should cover map type validation, multiple rings, callback error propagation, epoll timeout behavior, wraparound records, discarded samples, reserve `ENOSPC`/`E2BIG`, blocking reserve timeout, and cleanup after partially failed setup.
