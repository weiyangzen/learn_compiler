# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ringbuf_multi.c

## Purpose
This test validates multi-ring libbpf ring buffer management, ringbuf map size adjustment, map-in-map inner ringbuf setup, stable ring pointers after adding rings, and skipped-ring accounting.

## Important APIs/data structures
- `struct sample` mirrors ringbuf sample payload.
- `process_sample()` uses callback context to identify which ring delivered each sample and checks sequence/value pairs.
- `test_ringbuf_multi()` uses `test_ringbuf_multi.skel.h`, `ring_buffer__new()`, `ring_buffer__add()`, and `ring_buffer__ring()`.

## Control flow
The test opens the skeleton, verifies ringbuf max_entries are rounded to page size when changed before load, creates a prototype ringbuf fd as an inner map, sets it on `ringbuf_hash`, and loads the skeleton. It verifies post-load resizing fails, creates a ring buffer for `ringbuf1`, checks valid/invalid ring lookup, adds `ringbuf2`, and confirms the earlier ring pointer remains stable. After attach, it triggers records targeted at ring 0, missing ring slot 1, and ring 2; polling should process two records and BSS counters should report one skipped record and no drops.

## Dependencies
Requires generated skeleton, ringbuf map support, map-in-map inner fd setup, page-size rounding behavior, and libbpf multi-ring APIs.

## Integration points
The BPF program chooses target rings based on BSS fields. User space registers two callbacks with different context values to validate routing.

## Risks
Map sizing assumptions depend on libbpf rounding behavior. Ring pointer stability is an internal API contract that should be preserved but can be affected by data-structure changes.

## Test/build signals
Pass requires pre-load resize rounding, successful inner map fd setup/load, post-load resize rejection, ring lookup behavior, two processed records with expected ring contexts, `dropped == 0`, `skipped == 1`, and `total == 2`.
