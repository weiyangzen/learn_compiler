# Research: sources/gcc/libvtv/testsuite/libvtv.cc/register_set_pair.cc

## Purpose
This is a direct runtime-API stress test for `__VLTRegisterPair` and `__VLTRegisterSet`. It builds many fake vtable maps and repeatedly registers the same data to exercise duplicate insertions and symbol-unification logic inside the runtime rather than compiler-generated callsites.

## Important APIs/Data Structures
- The important arrays are `maps`, `fake_names`, and `fake_vts`.
- The key runtime APIs are `__VLTChangePermission`, `__VLTRegisterPair`, and `__VLTRegisterSet` (plus their debug variants under `VTV_DEBUG`).
- The synthetic symbol key format is an 8-byte header of length/hash followed by the name bytes in `key_buffer`.

## Control Flow
`main` flips permissions to read/write, generates fake symbol names, and then for each repeat and each map constructs a symbol-key blob, registers one fake vtable pointer with `RegisterPair`, and registers a 100-element array with `RegisterSet`.
After all insertions it flips permissions back to read-only.

## Dependencies
It depends on `vtv_utils.h`, `vtv_rts.h`, the runtime's protected-variable section support, and standard C allocation/string helpers.

## Integration Points
This file bypasses compiler instrumentation and drives the runtime APIs directly, so it is valuable for isolating bugs in set creation, insertion, permission flipping, and map-key handling.

## Risks
- `key_buffer` is globally allocated once and reused, so the test assumes the runtime copies any key material it needs for long-term use.
- The test is performance-oriented and has no semantic assertions beyond not crashing.

## Test/Build Signals
The main signal is that bulk registration under repeated duplicate inserts completes without assertion, abort, or permission faults.
