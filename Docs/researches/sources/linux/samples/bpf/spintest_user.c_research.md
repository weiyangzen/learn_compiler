# Research: sources/linux/samples/bpf/spintest_user.c

## Purpose
Loads the spinlock probe stress BPF object, attaches its programs, and prints kernel symbol names observed in the BPF map.

## Important APIs/Data Structures
Uses `links[20]`, libbpf object/program iteration, `map_fd` for `my_map`, and kallsyms lookup through `trace_helpers.h`.

## Control Flow
`main` loads kallsyms, opens `<argv0>.bpf.o`, loads it, finds `my_map`, attaches every program, then five times iterates map entries, asserts key equals value, prints resolved symbols, deletes entries, and sleeps.

## Dependencies
Depends on libbpf, kallsyms readability, kprobe/multi support, and paired `spintest.bpf.o`.

## Integration Points
Pairs with `spintest.bpf.c` and is built as `spintest`.

## Risks
Fixed `links[20]` assumes no more than twenty programs. Broad probes may fail to attach depending on kernel symbol availability or permissions. Assertions terminate the sample on unexpected map state.

## Test/Build Signals
Successful runs print `kprobing funcs:` followed by spin/map-related symbol names.
