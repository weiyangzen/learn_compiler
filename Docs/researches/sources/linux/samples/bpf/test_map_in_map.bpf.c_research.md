# Research: sources/linux/samples/bpf/test_map_in_map.bpf.c

## Purpose
- BPF-side map-in-map regression sample that checks outer array/hash-of-map lookups and validates regular versus inline inner-map lookup behavior during `connect()`.

## Important APIs/Data Structures
- `struct inner_a` and `struct inner_h` define array and hash inner map shapes.
- Outer maps include array-of-array/hash and hash-of-array/hash configurations for the user test cases.
- `do_reg_lookup()`, `do_inline_array_lookup()`, and `do_inline_hash_lookup()` read inner map values through different verifier paths.
- `SEC("ksyscall/connect")` entry `trace_sys_connect()` extracts a destination port and writes result maps.

## Control Flow
- On each `connect()` syscall, the program reads the sockaddr port, looks up configured inner maps from outer maps, and records lookup results.
- The sample deliberately exercises both matching and mismatched inner map types to check verifier and runtime behavior.
- Result maps are updated for the user program to assert expected magic values and error codes.

## Dependencies
- Requires BPF syscall/kprobe attachment support, map-in-map support, CO-RE/BTF style helper macros, and `bpf_probe_read_user()` access to user sockaddr data.
- Uses Linux BPF map definitions and helper APIs only from the sample file's included headers.

## Integration Points
- Loaded and populated by `test_map_in_map_user.c`, which provides concrete inner map fds and reads result maps.
- The section name and map names are part of the skeleton/user-loader ABI.

## Risks
- Verifier behavior around inline map lookup typing is subtle; changing inner map definitions can alter expected acceptance or result values.
- The syscall hook depends on a `connect()` call with an IPv6 sockaddr layout matching what the user test sends.

## Test/Build Signals
- Build signal is successful BPF object generation with map-in-map definitions accepted.
- Runtime success is the user test printing or asserting all map-in-map cases as expected.
