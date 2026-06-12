# Research: sources/linux/net/netfilter/nf_flow_table_procfs.c

## Purpose
`nf_flow_table_procfs.c` exposes per-CPU flow-table workqueue counters through `/proc/net/stat/nf_flowtable`.

## Important APIs/data structures
- `nf_flow_table_init_proc()` creates the proc entry for one network namespace.
- `nf_flow_table_fini_proc()` removes the proc entry.
- `nf_flow_table_cpu_seq_ops` iterates possible CPUs and prints `struct nf_flow_table_stat` counters.

## Control flow
The seq start function returns `SEQ_START_TOKEN` for the header and then advances to the first possible CPU. The next function continues scanning `nr_cpu_ids` and returns per-CPU stat pointers. The show function prints a fixed header or the three counters: `count_wq_add`, `count_wq_del`, and `count_wq_stats`.

## Dependencies
This file depends on procfs, seq_file, per-net proc stat directories, and the per-CPU stat allocation performed in `nf_flow_table_core.c`.

## Integration points
`nf_flow_table_core.c` calls `nf_flow_table_init_proc()` during per-net flow-table initialization and `nf_flow_table_fini_proc()` during per-net exit. `nf_flow_table_offload.c` updates the counters around queued offload work.

## Risks
The iterator must skip impossible CPUs and keep `*pos` consistent for seq_file semantics. The proc file assumes `net->ft.stat` is allocated before creation and remains live until after removal.

## Test/build signals
With procfs enabled, `/proc/net/stat/nf_flowtable` should appear per namespace and show stable columns. Hardware offload add/delete/stats operations should increment and decrement the counters without underflow.
