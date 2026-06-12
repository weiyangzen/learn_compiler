# Research: sources/linux/tools/testing/selftests/bpf/progs/wq_failures.c

## Purpose
This file contains negative verifier tests for BPF workqueue misuse. It ensures workqueue kfuncs reject non-map arguments, wrong map ownership, non-workqueue pointers, bad offsets, and variable workqueue offsets.

## Important APIs/Data Structures
The file defines `struct elem { struct bpf_wq w; }`, an array map, and an LRU hash map. It uses `bpf_wq_init`, `bpf_wq_set_callback`, `bpf_map_lookup_elem`, `bpf_get_prandom_u32`, and two callback functions that call testmod kfuncs.

## Control Flow
Each entry program looks up an array element and then intentionally passes invalid arguments: a stack key instead of a map, the wrong map for an embedded workqueue, a pointer to the map value rather than the `bpf_wq` field, an off-by-one workqueue pointer, or a pointer computed with an unknown offset.

## Dependencies
It depends on experimental BPF workqueue kfuncs, verifier BTF/type checks for map values, and `bpf_misc.h` log-level and failure annotations.

## Integration Points
These programs are verifier selftests. The loader expects BPF program load failure with anchored messages around `bpf_wq_init` or `bpf_wq_set_callback`.

## Risks
The tests match specific verifier text and helper numbers may shift in logs, although anchor messages reduce that risk. Workqueue verifier logic is relatively new and tightly tied to map BTF.

## Test/Build Signals
Expected signal is successful object compilation followed by load failure for every program with the annotated message fragments.
