# Research: sources/linux/tools/testing/selftests/net/sample_map_ret0.bpf.c

## Purpose
`sample_map_ret0.bpf.c` is a tiny XDP BPF program intended to load reliably while still exercising map definitions and map lookups. It returns XDP action `0` only if both map lookups succeed.

## Important APIs and Data Structures
The file defines two BPF maps with BTF-style map declarations: `htab`, a `BPF_MAP_TYPE_HASH` keyed by `__u32` with `long` values and two entries, and `array`, a `BPF_MAP_TYPE_ARRAY` keyed by `__u32` with `long` values and two entries. The sole program is `SEC("xdp") int func()`.

## Control Flow
`func` initializes keys, calls `bpf_map_lookup_elem` on `htab`, returns `1` if the lookup fails, then calls `bpf_map_lookup_elem` on `array` and returns `1` on failure. If both lookups produce values, the function returns `0`.

## Dependencies
It depends on Linux BPF headers and libbpf's `bpf_helpers.h` section/map declaration macros. It must be compiled as a BPF object with a target that accepts XDP programs.

## Integration Points
The sample is likely used by net selftests that need a simple XDP object with maps to exercise attach/load/control paths. The program and maps are discoverable by ELF section names and libbpf metadata.

## Risks
The array lookup uses a `__u64 key64` while the map key type is `__u32`; BPF verifier and helper semantics only read the key size declared by the map, but the mismatch is easy to misread. Without userspace populating the hash map, the hash lookup returns NULL and the program returns `1`.

## Test/Build Signals
Build success confirms libbpf/BPF headers and BTF map syntax are available. Runtime success for the intended control-path use is primarily successful BPF object load; behavior at packet time depends on map contents.
