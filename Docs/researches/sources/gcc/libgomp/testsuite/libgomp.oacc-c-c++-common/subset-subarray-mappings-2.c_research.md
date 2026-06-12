# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subset-subarray-mappings-2.c

## Purpose
Checks that multiple `create` mappings may be packed into a single device allocation and that subsequent subset `pcopyin` lookups resolve to the expected rebased addresses inside that allocation.

## Important APIs/Data Structures
Uses OpenACC profiling callbacks for `acc_ev_alloc` and `acc_ev_free`, `acc_deviceptr`, `acc_pcopyin`, `acc_delete`, and `acc_is_present`. The main data are three heap buffers `block1`, `block2`, and `block3` of `SIZE` bytes plus alignment helpers copied from the other subset-mapping tests.

## Control Flow
`main` registers callbacks, allocates the three host blocks, enters a `#pragma acc data create` region, records device pointers to interior offsets, and asserts those offsets match a single packed device object in reverse order. It then increments reference counts via `acc_pcopyin`, deletes the base mappings, verifies the objects remain present until region exit, and finally checks that a single free event released the packed object.

## Dependencies
Depends on `<openacc.h>`, `<acc_prof.h>`, and standard runtime headers. The `dg-skip-if` guard excludes `ACC_MEM_SHARED=1` where explicit mapping behavior is not meaningful.

## Integration Points
Exercises the same libgomp allocation-packing logic as the larger subset test but in a smaller standalone case focused on `create` plus `pcopyin`. It also validates the profiling callback path for packed allocations.

## Risks
The test assumes a specific packed ordering and exact allocation size, which can be brittle if runtime layout policy changes. It also assumes `acc_delete` only drops references until the surrounding data region exits.

## Test/Build Signals
This is a run-time assertion test with no variant wrappers. Success is the combination of expected callback transitions, exact device-pointer offset relationships, and final absence of all three mappings.
