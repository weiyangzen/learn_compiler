# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ringbuf.c

## Purpose
This file tests ring buffer reservation pointer rules. It verifies that reserved ringbuf memory must be submitted or discarded with zero offset and that ringbuf memory can be passed to helpers where the helper argument contract permits a memory buffer.

## Important APIs/Data Structures
The source declares `map_ringbuf` as `BPF_MAP_TYPE_RINGBUF`. Programs call `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`, and in the XDP case `bpf_fib_lookup`. The reserved pointer is modeled as `ringbuf_mem`.

## Control Flow
The first socket test reserves 8 bytes, writes into the reservation, then adds a constant offset before submit, expecting rejection. The second reserves memory, derives an invalid offset through scalar arithmetic, and submits through that shifted pointer. The XDP success case reserves memory and passes it as the params buffer to `bpf_fib_lookup` before submitting the original reservation.

## Dependencies
The fixture depends on verifier reference tracking for ringbuf reservations, pointer-offset validation for release functions, helper memory argument validation, and XDP helper availability.

## Integration Points
It integrates with both socket and XDP program types. The ringbuf map declaration is required for libbpf to create the reservation source, and expected verifier messages validate release-function rules.

## Risks
Ringbuf reservation pointers have reference semantics; failing to submit/discard on all paths can introduce leak diagnostics that obscure the intended offset failure. Helper prototype changes for `bpf_fib_lookup` could affect the successful memory-buffer case.

## Test/Build Signals
Expected failures are `R1 must have zero offset when passed to release func` and a range error for `R7`. The helper-passing case should load successfully and return zero.
