# Research: sources/linux/tools/testing/selftests/bpf/progs/wq.c

## Purpose
This file provides positive tests for BPF workqueue support across map types and callback sleepability. It verifies initialization, callback assignment, and starting `struct bpf_wq` embedded in map values.

## Important APIs/Data Structures
It defines `struct hmap_elem` with timer, spin lock, and `struct bpf_wq work`, plus `struct elem` with `ok_offset` and `struct bpf_wq w`. Maps include preallocated hash `hmap`, no-prealloc hash `hmap_malloc`, array `array`, and LRU hash `lru`. Globals `ok` and `ok_sleepable` record callback completion.

## Control Flow
Helper routines insert or look up map elements, locate the embedded workqueue, call `bpf_wq_init`, set either `wq_callback` or `wq_cb_sleepable`, and start the work. Entry programs cover array use from TC and syscall contexts, hash maps, no-prealloc hash maps, LRU maps, and a map/no-BTF style failure-oriented path.

## Dependencies
It depends on `bpf_experimental.h`, BPF workqueue kfuncs, `bpf_testmod` kfuncs for callback verification, map BTF metadata, and `bpf_misc.h` return annotations.

## Integration Points
The selftest harness invokes the entry programs and checks return values and global bitmasks. The callbacks integrate with kernel workqueue execution and test both normal and sleepable kfunc call contexts.

## Risks
Workqueue behavior depends on map value layout and BTF. Async callback execution can make tests sensitive to scheduling if userspace checks state too early.

## Test/Build Signals
Expected build signal is successful BPF compilation with experimental kfunc declarations. Runtime success is zero return from the entry programs and updates to `ok` or `ok_sleepable` bits for the chosen keys.
