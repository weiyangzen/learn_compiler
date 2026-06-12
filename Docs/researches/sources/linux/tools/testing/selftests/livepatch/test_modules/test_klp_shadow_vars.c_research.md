# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_shadow_vars.c

## Purpose
Kernel module that exercises the livepatch shadow variable API over multiple simulated objects and IDs.

## Important APIs/Data Structures
Uses `klp_shadow_get`, `klp_shadow_alloc`, `klp_shadow_get_or_alloc`, `klp_shadow_free`, `klp_shadow_free_all`, constructor/destructor callbacks, `struct test_object`, `SV_ID1`, `SV_ID2`, and pointer-ID logging helpers.

## Control Flow
Init normalizes pointer logging, checks empty lookup, allocates two shadow variables for each of three objects, verifies retrieval, checks `get_or_alloc` returns existing storage, frees one ID per object with destructor, verifies the other ID remains, then frees all remaining shadows. Error paths free all allocated shadows.

## Dependencies
Depends on livepatch shadow variable APIs, slab allocation, and kernel list helpers.

## Integration Points
Driven by `test-shadow-vars.sh`, which compares the exact pointer-normalized log stream.

## Risks
Log order and pointer ID allocation are part of the test contract. Allocation failure paths must avoid leaking shadow variables.

## Test/Build Signals
Successful module load emits the full expected get/alloc/free log and returns `0`; unload has no custom behavior.
