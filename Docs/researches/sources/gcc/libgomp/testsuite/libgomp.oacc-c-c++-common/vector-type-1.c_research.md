# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-type-1.c

## Purpose
Checks that GCC vector extension types can be copied into an OpenACC parallel region, read elementwise on the device, reassigned there, and copied back correctly.

## Important APIs/Data Structures
Defines `vector int` via `__attribute__((vector_size(...)))`. The only key object is `vi`, first initialized with four known integers and then overwritten in the device region by another vector literal.

## Control Flow
`main` initializes `vi`, enters `#pragma acc parallel copy(vi)`, validates the incoming lane values, assigns a new vector `vi_`, then exits and revalidates the copied-back values on the host.

## Dependencies
Depends on GCC vector extensions and OpenACC data-copy support for aggregate scalar/vector types. It uses `__builtin_abort` for failure.

## Integration Points
Exercises the interaction between front-end vector-type lowering and OpenACC data environment handling. It is useful for catching ABI or copy-size mistakes for non-scalar mapped objects.

## Risks
Only one vector width and element type are covered, so broader vector-type support could still regress elsewhere. Device-side lane indexing semantics also depend on GCC vector extension behavior remaining stable.

## Test/Build Signals
This is a straightforward run-time test. Success requires both the incoming and outgoing vector lane checks to pass.
