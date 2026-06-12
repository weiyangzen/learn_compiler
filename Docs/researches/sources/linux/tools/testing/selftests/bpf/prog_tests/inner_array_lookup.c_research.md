# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/inner_array_lookup.c

## Purpose
Verifies lookup/update behavior for an inner array map reached through a BPF program attachment.

## Important APIs/Data Structures
Uses `inner_array_lookup.skel.h`, map `inner_map1`, key 3, userspace `bpf_map_update_elem()` and `bpf_map_lookup_elem()`, and skeleton attach helpers.

## Control Flow
The test opens/loads and attaches the skeleton, updates index 3 of `inner_map1` to 1, then looks it up after the attached BPF program has a chance to alter it, expecting value 2.

## Dependencies
Requires generated skeleton and kernel support for the map-in-map/inner-array pattern used by the BPF program.

## Integration Points
Connects userspace access to an inner map with BPF-side lookup/mutation logic.

## Risks
The test assumes attach side effects occur before the final lookup. Userspace does not assert return values for the map update/lookup calls, so failures would surface mainly through final value mismatch.

## Test/Build Signals
Passing signals are successful skeleton load/attach and final value at key 3 equal to 2.
