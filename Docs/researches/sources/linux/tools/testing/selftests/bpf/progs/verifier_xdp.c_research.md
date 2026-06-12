# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_xdp.c

## Purpose
This small verifier fixture validates XDP context access and use of `bpf_xdp_store_bytes` with data sourced from a read-only map.

## Important APIs/Data Structures
It defines `map_array_ro`, a one-entry array map with `BPF_F_RDONLY_PROG`. Programs use `struct xdp_md` fields, `bpf_map_lookup_elem`, and `bpf_xdp_store_bytes`.

## Control Flow
The first program reads `xdp_md.ingress_ifindex`, returns `1` if it is at least one, and otherwise returns zero. The second saves the XDP context, looks up key zero in the read-only map, and if present passes the map value pointer as the source buffer to `bpf_xdp_store_bytes`.

## Dependencies
It depends on libbpf helpers, `bpf_misc.h`, XDP context field offsets, and support for the XDP store-bytes helper.

## Integration Points
The programs are loaded by the verifier test harness as `SEC("xdp")` cases. The read-only map validates map flag handling in helper argument checks.

## Risks
The test can fail if `bpf_xdp_store_bytes` helper availability or read-only map argument policy changes. Field offset assumptions are generated through `offsetof`, reducing layout risk.

## Test/Build Signals
Expected signal is successful load of both programs, with return values matching `__retval(1)` and `__retval(0)` under the selftest harness.
