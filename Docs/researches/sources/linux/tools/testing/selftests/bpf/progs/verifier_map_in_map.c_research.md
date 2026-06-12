# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_map_in_map.c

## Purpose
This file validates verifier behavior for maps that contain map pointers. It checks lookup of inner maps, state pruning when inner map values are reused, non-null map pointer properties, invalid pointer arithmetic, missing null checks, and ring-buffer dynptr handling through a map-in-map indirection.

## Important APIs/Data Structures
The source declares `map_in_map` as `BPF_MAP_TYPE_ARRAY_OF_MAPS` with an inner array map template, and `rb_in_map` as an array of ringbuf maps. `struct rb_ctx` stores a ringbuf map pointer and `struct bpf_dynptr`. Helpers include `bpf_map_lookup_elem`, `bpf_get_smp_processor_id`, `bpf_ringbuf_reserve_dynptr`, and `bpf_ringbuf_submit_dynptr`.

## Control Flow
Early naked programs look up an inner map through `map_in_map`, optionally check for null, and then perform a second lookup on the returned inner map pointer. Negative paths add to a map pointer or pass an unchecked `map_value_or_null` as a map pointer. Non-null tests compare global map pointers and checked inner map pointers to zero, including spill/fill through stack. The final C path reserves a dynptr from an inner ringbuf map and submits it if the saved map pointer is non-null.

## Dependencies
The tests depend on map-in-map BTF map definitions, inner-map pointer typing, ringbuf dynptr reference tracking, and verifier pruning that distinguishes map pointers from nullable map values.

## Integration Points
The fixture integrates with libbpf map declaration syntax and verifier expected-log annotations. The ringbuf case is a higher-level C integration point for dynptr reference-release correctness.

## Risks
Map declaration shape is semantically important. If an inner map template changes type, verifier expectations around read-only `bpf_array` map pointers or dynptr release may change. The ringbuf helper path can fail with reference leak diagnostics if nullability is tracked incorrectly.

## Test/Build Signals
Signals include successful map-in-map access, `processed 15 insns` for pruning, failures for `pointer arithmetic on map_ptr prohibited` and `type=map_value_or_null expected=map_ptr`, and successful ringbuf dynptr reservation/submission without reference leaks.
