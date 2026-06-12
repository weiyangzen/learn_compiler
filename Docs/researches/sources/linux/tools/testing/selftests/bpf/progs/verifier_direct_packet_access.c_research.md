# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_direct_packet_access.c

## Purpose
This large verifier suite exercises direct packet access for tc and socket programs. It covers packet pointer range checks, data/data_end arithmetic, writes, alignment, scalar-derived offsets, branch pruning, subprogram effects, non-linear packet handling, and range invalidation after pointer arithmetic.

## Important APIs/Data Structures
Most tests are naked assembly programs using `struct __sk_buff` packet context fields, `data`, and `data_end`. The file uses flags including `BPF_F_ANY_ALIGNMENT`, `BPF_F_STRICT_ALIGNMENT`, and `BPF_F_TEST_STATE_FREQ`, plus macro-generated non-linear packet cases.

## Control Flow
Each program derives a packet pointer from ctx, compares it with `data_end`, then performs reads or writes that are either within or outside the proven range. Later cases combine packet pointers with immediates or scalar registers, call subprograms, force verifier state pruning, and verify that subtract/add paths clear packet range metadata when required.

## Dependencies
It depends on Ethernet and BPF UAPI headers, libbpf helpers, and `bpf_misc.h`. The tests rely on verifier packet range analysis, alignment mode, subprogram state propagation, and tc-specific direct packet write permissions.

## Integration Points
The `SEC("tc")` and `SEC("socket")` annotations select packet access rules. The selftest harness validates return values and rejection messages such as invalid packet access, pointer arithmetic on `pkt_end`, misaligned packet access, and scalar memory access after invalid spills.

## Risks
This file is highly sensitive to verifier range-analysis refinements. Better precision can turn failures into successes, while stricter pruning or alignment behavior can reject accepted programs. Exact register ids in error messages are also fragile.

## Test/Build Signals
A passing run includes many accepted bounded access patterns and targeted failures for unchecked, out-of-range, misaligned, or invalid `data_end` arithmetic cases. State-frequency tests should still converge without changing expected verifier outcomes.
