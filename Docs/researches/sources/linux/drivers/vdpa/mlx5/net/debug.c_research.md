# Research: sources/linux/drivers/vdpa/mlx5/net/debug.c

## Purpose
`debug.c` provides debugfs visibility for mlx5 vDPA network steering and queue resources. It exposes the TIR number, RX flow table ID, and optional per-MAC/VLAN RX steering counters.

## Important APIs/data structures
The file uses `struct mlx5_vdpa_net`, `struct macvlan_node`, and `struct mlx5_vdpa_counter`. `DEFINE_SHOW_ATTRIBUTE()` creates debugfs file operations for `tirn`, `rx_flow_table`, `packets`, and `bytes`. Optional counter support is compiled only when `CONFIG_MLX5_VDPA_STEERING_DEBUG` is enabled.

## Control flow
`mlx5_vdpa_add_debugfs()` creates a device-named directory under the mlx5 device debugfs root and an `rx` subdirectory. Resource-specific add/remove helpers create or remove `tirn` and `table_id` files. With steering debug enabled, `mlx5_vdpa_add_rx_counters()` creates directories for untagged or VLAN-specific rules, then `ucast` and `mcast` subdirectories with `packets` and `bytes` files. Show functions query hardware flow counters when read.

## Dependencies
The file depends on Linux debugfs, seq_file helpers, mlx5 flow steering APIs, and declarations from `mlx5_vnet.h`. Counter querying depends on mlx5 flow counter objects allocated by the steering code in `mlx5_vnet.c`.

## Integration points
`mlx5_vnet.c` calls debugfs add/remove helpers during vq resource setup/teardown, TIR creation/destruction, RX flow table creation/destruction, and MAC/VLAN rule lifecycle. Kconfig option `MLX5_VDPA_STEERING_DEBUG` controls whether counter-specific code is active.

## Risks
Debugfs creation can fail or return error pointers; the code tolerates some failures by clearing dentries, but partial counter directory creation can leave fewer files than expected. Reads call hardware counter queries and can fail if counters were removed concurrently, so teardown ordering with debugfs removal matters.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_MLX5_VDPA_STEERING_DEBUG`. Runtime signals include debugfs directories under the mlx5 device root, readable `rx/tirn` and `rx/table_id`, optional counter files for MAC/VLAN rules, and recursive cleanup on vDPA device teardown.
