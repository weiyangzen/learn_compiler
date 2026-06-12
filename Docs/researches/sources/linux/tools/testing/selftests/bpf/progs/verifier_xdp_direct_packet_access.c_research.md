# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_xdp_direct_packet_access.c

## Purpose
This large verifier fixture exhaustively tests direct XDP packet and metadata bounds checks. It verifies which comparison forms against `data_end`, `data`, and `data_meta` establish safe access windows.

## Important APIs/Data Structures
The file uses naked XDP assembly programs over `struct xdp_md` fields `data`, `data_end`, and `data_meta`. It relies on annotations such as `__success`, `__failure`, `__msg`, `__retval(0)`, and `BPF_F_ANY_ALIGNMENT`.

## Control Flow
Each program loads packet or metadata pointers, adjusts a candidate pointer by a small constant, performs one relational comparison, and then attempts a load at a related negative offset. The first group covers `data` versus `data_end` with `>`, `<`, `>=`, and `<=` variants, including good corner cases and bad off-by-one cases. The later group repeats the same pattern for `data_meta` relative to `data`.

## Dependencies
It depends on XDP program type semantics, `struct xdp_md` layout, `bpf_misc.h`, and the verifier's packet range inference for relational comparisons.

## Integration Points
The selftest harness treats each `SEC("xdp")` function as a separate verifier case. The expected failures assert either pointer arithmetic on `pkt_end`, out-of-range min/max, or packet offset diagnostics.

## Risks
This file is intentionally diagnostic-heavy and brittle to verifier message changes. It also encodes boundary policy precisely, so off-by-one verifier changes will surface as many failures.

## Test/Build Signals
Passing tests require safe comparison/access pairs to load and return zero, while bad access pairs fail with the annotated verifier messages. The broad matrix makes mass regressions easy to spot.
