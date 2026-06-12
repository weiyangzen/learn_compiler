# Research: sources/linux/tools/testing/selftests/bpf/bpf_arena_htab.h

## Purpose
Implements a simple hash table stored in BPF arena memory.

## Important APIs/data structures
Defines `struct htab_bucket`, `struct htab`, and `struct hashtab_elem`, plus `htab_lookup_elem`, `htab_update_elem`, and `htab_init`. Buckets are intrusive arena lists from `bpf_arena_list.h`.

## Control flow
Lookup selects a bucket from `hash & (n_buckets - 1)`, walks the list, and returns the element value or zero. Update allocates a new element, fills key/hash/value, adds it at the bucket head, and removes/frees any old matching element. Init allocates two arena pages for buckets and computes bucket count.

## Dependencies
Includes `errno.h`, `bpf_arena_alloc.h`, and `bpf_arena_list.h`; assumes a global arena map symbol and arena kfunc support.

## Integration points
Provides reusable BPF-side map-like behavior for arena tests without using kernel BPF hash-map operations.

## Risks
The hash function is identity and bucket count assumes a power-of-two mask. Update allocation failure returns `-ENOMEM`. There is no locking, so concurrent use needs external constraints.

## Test/build signals
BPF tests using this header should compile and perform lookup/update/init paths without verifier pointer-cast failures.
