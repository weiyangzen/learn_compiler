# Research: sources/linux/samples/bpf/tracex4_user.c

## Purpose
- User-space scanner for the memory allocation tracing sample, periodically printing allocation records that remain in the BPF map.

## Important APIs/Data Structures
- `struct pair` mirrors the BPF map value layout.
- `time_get_ns()` provides current time for age calculations.
- `print_old_objects()` iterates map keys with `bpf_map_get_next_key()` and reads values with `bpf_map_lookup_elem()`.
- `main()` loads/attaches the BPF object and repeatedly prints old entries.

## Control Flow
- The program attaches allocation/free probes, then loops over the map at intervals.
- Entries older than the chosen age threshold are printed while newer entries are skipped.

## Dependencies
- Depends on libbpf and the map layout in `tracex4.bpf.c`.
- Requires allocator probe attachment to succeed.

## Integration Points
- Consumes the outstanding-allocation map maintained by `tracex4.bpf.c`.
- Demonstrates user-space map iteration over a live tracing map.

## Risks
- The map changes while being iterated, so entries can disappear or appear between key and value reads.
- Long-running tracing can grow map pressure under allocation-heavy workloads.

## Test/Build Signals
- Passing signal is periodic output of old allocation objects or empty scans without errors.
- Load/attach or map iteration errors cause non-zero exit or printed diagnostics.
