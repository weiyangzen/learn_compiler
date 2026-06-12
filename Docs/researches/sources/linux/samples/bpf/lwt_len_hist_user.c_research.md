# Research: sources/linux/samples/bpf/lwt_len_hist_user.c

## Purpose
Reads the pinned LWT packet-length histogram map and prints aggregated per-bucket counts.

## Important APIs/Data Structures
Uses `MAX_INDEX`, `MAX_STARS`, `stars`, dynamic `values[nr_cpus]`, and `data[MAX_INDEX]`.

## Control Flow
`main` opens `/sys/fs/bpf/tc/globals/lwt_len_hist_map`, iterates map keys, sums per-CPU values for each bucket, tracks max key/value, and prints log2 length ranges with bar charts.

## Dependencies
Depends on libbpf's `bpf_num_possible_cpus`, BPF map syscalls, the pinned map created by `lwt_len_hist.bpf.c`, and bpffs.

## Integration Points
Called by `lwt_len_hist.sh` after traffic generation.

## Risks
If the map is empty, `max_value` remains zero and `stars` can divide by zero when printing if max_key is nonzero. Keys at or above 64 are skipped with an error.

## Test/Build Signals
Successful execution prints bucket rows. Failure to open the pinned map prints `bpf_obj_get` error details.
