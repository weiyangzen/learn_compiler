# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.c

## Purpose
This file implements mlx5 Socket-Direct multi-PF combining. It discovers PFs belonging to the same SD group, chooses a primary, disconnects secondary TX networking from the wire, aliases the primary TX flow table into secondary devices, exposes debugfs group information, and routes auxiliary-device access to the primary when appropriate.

## Important APIs/Data Structures
Public APIs are `mlx5_sd_init`, `mlx5_sd_cleanup`, channel-index helpers, `mlx5_sd_primary_get_peer`, `mlx5_sd_get_adev`, and `mlx5_sd_put_adev`. `struct mlx5_sd` records group id, host bus count, devcom component, debugfs directory, state, primary/secondary role, primary secondaries and TX flow table, or secondary primary pointer and alias object id.

Local helpers query MPIR and NIC vport SD group information, test feature support, register/unregister with devcom, create the primary flow table and cross-VHCA access permission, create/destroy secondary alias flow tables, set secondary silent L2 behavior, and reset secondary TX root flow tables.

## Control Flow
`mlx5_sd_init` first runs `sd_init`, which limits support to PFs, skips ECPF, reads SD group data, checks MPIR support and Socket-Direct mode, validates host bus count and required capabilities, allocates `struct mlx5_sd`, and stores it on the device. It then registers the device in a devcom SD group. Once all expected group members are present, the lowest PCI bus number becomes primary and peers are recorded.

When the group is ready, a random alias key is generated. The primary creates an egress flow table and allows other VHCAs to access it. Each secondary enters silent L2 mode, creates an alias object for the primary flow table, and sets its TX root to that alias. Debugfs files describe group id, primary, and secondary devices. Cleanup reverses secondary setup, destroys the primary table/debugfs entries, clears peer pointers, marks the devcom component not ready, unregisters, and frees state.

`mlx5_sd_get_adev` returns the caller's auxiliary device for non-SD or primary contexts. For secondaries it locks the devcom component, obtains a reference to the primary auxiliary device for the requested index, drops devcom, locks the primary device, rechecks readiness, and returns the primary auxiliary device. `mlx5_sd_put_adev` unlocks and drops only when a different actual device was returned.

## Dependencies
The file depends on mlx5 devcom grouping, flow table creation and cross-VHCA alias commands, vport SD group queries, MPIR register queries, flow-steering command helpers, debugfs, PCI bus metadata, random bytes, and auxiliary device lifetime APIs.

## Integration Points
Core initialization and cleanup call `mlx5_sd_init` and `mlx5_sd_cleanup`. Channel mapping helpers let users spread channel indices across primary and secondary devices. Auxiliary-device users call `mlx5_sd_get_adev` to bind secondary service requests to primary services when devices are combined.

## Risks
The implementation currently supports a maximum group size of two; firmware advertising more host buses is skipped. Setup is all-or-nothing across the group, so failure while configuring a secondary must unwind already configured secondaries and the primary. Lock ordering is documented to avoid ABBA deadlocks, but `mlx5_sd_get_adev` drops devcom before taking the primary auxiliary device lock and must recheck readiness. Cross-VHCA alias keys and object ids must match exactly or secondary TX steering will fail.

## Test/Build Signals
Tests should cover non-PF/ECPF/no-group skips, unsupported capability paths, complete two-PF combine/uncombine, error injection in primary allow-access and secondary alias/root setup, debugfs contents, channel-index mapping, and auxiliary-device redirection from secondary to primary during normal and removal races.
