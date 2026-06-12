# Research: sources/linux/kernel/bpf/ringbuf.c

## Purpose
This file implements BPF ring buffer and user ring buffer maps. It provides mmap/poll support, kernel-producer helpers for reserve/submit/discard/output/query and dynptr variants, overwrite-mode support, and user-producer draining through a BPF callback.

## Important APIs/Data Structures
`struct bpf_ringbuf` contains wait queue, irq work, mask, page array, overwrite flag, producer spinlock, user-consumer busy bit, consumer/producer/pending/overwrite positions, and double-mapped data. `struct bpf_ringbuf_map` embeds `struct bpf_map` and a ring buffer pointer. Record headers use `struct bpf_ringbuf_hdr`. Public helper prototypes include `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`, `bpf_ringbuf_discard`, `bpf_ringbuf_output`, `bpf_ringbuf_query`, dynptr reserve/submit/discard, and `bpf_user_ringbuf_drain`. Map ops are `ringbuf_map_ops` and `user_ringbuf_map_ops`.

## Control Flow
Map allocation validates flags, zero key/value sizes, power-of-two page-aligned size, allocates metadata and data pages, duplicates data pages in the vmapped address range to make wraparound contiguous, and initializes positions and wait queues. Kernel reserve locks the producer spinlock, advances `pending_pos` past committed records, checks free space against consumer and pending positions, advances `overwrite_pos` if overwrite mode needs to drop old records, writes a busy header, and publishes `producer_pos`. Submit/discard clears the busy bit, optionally sets discard, and wakes waiters based on flags or consumer position. User ringbuf drain uses an atomic busy bit, validates user-produced headers and positions, wraps samples in a local dynptr, invokes a callback, advances consumer position, and wakes producers when appropriate.

## Dependencies
The file depends on BPF map core, BTF IDs, vmalloc/vmap/remap support, page allocation, wait queues, poll, irq work, raw resched-aware spinlocks, memory ordering primitives, dynptr helpers, and BPF helper prototype definitions.

## Integration Points
Userspace maps ring buffers through map mmap ops and waits through poll. BPF programs call helper functions to write samples or drain user-produced samples. Verifier uses helper prototypes to enforce object release and dynptr rules. Ringbuf map metadata participates in map introspection and memory accounting.

## Risks
Memory ordering and position arithmetic are critical. Kernel producers must not overrun pending uncommitted records, while user ringbuf consumers must reject malformed producer positions, busy/discard states, and oversized samples. Overwrite mode must advance only on record boundaries. Mmap permissions differ for kernel-producer and user-producer maps; incorrect permissions would let userspace corrupt kernel-tracked positions. Holding the user ringbuf busy bit across callbacks intentionally serializes consumers but can return `-EBUSY`.

## Test/Build Signals
Build signals include BPF helper prototypes, BTF IDs, vmalloc mmap support, and dynptr support. Runtime tests should cover mmap permission rules, poll readiness, reserve/submit/discard/output helpers, no-wakeup/force-wakeup flags, overwrite mode, dynptr lifecycle, malformed user samples, callback drain limits, and memory usage reporting.
