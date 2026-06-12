# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/structured-dynamic-lifetimes-8.c

## Purpose
Validates OpenACC structured data-lifetime rules when one mapped object is copied out and another is copied in inside an enclosing `acc data` region. The test checks that `block1` leaves device presence at the right point while `block2` remains present across the region transition.

## Important APIs/Data Structures
Uses `acc_copyin`, `acc_copyout`, and `acc_is_present` from `<openacc.h>` when `OPENACC_API` is enabled, or equivalent `#pragma acc enter/exit data` directives otherwise. The only data structures are two heap-allocated `char *` buffers of fixed `SIZE`.

## Control Flow
`main` allocates `block1` and `block2`, maps `block1`, enters a structured `acc data` region covering both buffers, then inside that region explicitly removes `block1` and adds `block2`. Assertions verify device presence inside the region, after the region, and after final cleanup.

## Dependencies
Depends on the OpenACC runtime, `assert`, and `malloc/free`. The `dg-skip-if` directive excludes shared-memory configurations where the mapping semantics under test do not apply.

## Integration Points
Exercises the compiler lowering path for both directive-based and runtime-library-based mapping operations. It also relies on the runtime's mapping table behavior for nested data regions and structured lifetime teardown.

## Risks
The test is sensitive to runtimes that collapse mapping lifetimes too early or that fail to detach a submapping from the enclosing region. Any backend that treats host and device memory as implicitly shared can hide the intended bug.

## Test/Build Signals
This is a run-time test with no custom build flags beyond the skip guard. Success is indicated entirely by `assert` checks on `acc_is_present` transitions.
