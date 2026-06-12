# Research: sources/linux/net/tls/tls_proc.c

## Purpose
This file exposes per-network-namespace kTLS statistics through procfs as `tls_stat`. It translates the TLS SNMP MIB counters into a simple seq_file text table.

## Important APIs/data structures
- `tls_mib_list[]` maps printable names such as `TlsCurrTxSw`, `TlsRxDevice`, `TlsDecryptError`, and rekey counters to `LINUX_MIB_*` TLS counter IDs.
- `tls_statistics_seq_show()` batches per-CPU SNMP fields into a local `unsigned long` array and prints one name/value pair per line.
- `tls_proc_init()` and `tls_proc_fini()` are per-net lifecycle hooks called from the main TLS pernet operations.

## Control flow
- On namespace init, `tls_proc_init()` creates `net->proc_net/tls_stat` when `CONFIG_PROC_FS` is enabled.
- Reading the file invokes `tls_statistics_seq_show()`, which calls `snmp_get_cpu_field_batch_cnt()` over `net->mib.tls_statistics` and emits the values.
- Namespace teardown calls `tls_proc_fini()` to remove the proc entry.

## Dependencies
- Uses procfs (`proc_create_net_single`, `remove_proc_entry`) and seq_file.
- Uses SNMP helpers and the per-net TLS MIB storage allocated in `tls_main.c`.
- Compiles most functionality only under `CONFIG_PROC_FS`, but the init/fini symbols remain available.

## Integration points
- Integrated by `tls_init_net()` and `tls_exit_net()` in `tls_main.c` after per-CPU TLS statistics allocation.
- Counter producers are spread across TLS setup, software/device offload, decrypt error, no-padding, and rekey paths.

## Risks
- The printed order must stay aligned with `tls_mib_list[]`; adding counters elsewhere without adding names here hides observability.
- `tls_proc_fini()` always calls `remove_proc_entry()`, so procfs-disabled builds depend on the kernel providing a harmless stub or compatible declaration.
- The function assumes `net->mib.tls_statistics` exists before proc creation and remains until after proc removal.

## Test/build signals
- With `CONFIG_PROC_FS=y`, `cat /proc/net/tls_stat` should show all listed counters, including zero values in new namespaces.
- Net namespace create/destroy tests should show no leaks or stale proc entries.
- kTLS send/recv and rekey tests should increment the expected fields visible through this file.
