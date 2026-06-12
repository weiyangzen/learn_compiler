# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.c

## Purpose
`psp.c` implements mlx5e PSP offload control-plane support: RX/TX flow-steering tables, PSP crypto rule counters, PSP device registration, SPI/key generation, TX key lifecycle, key rotation, stats reporting, and device initialization/cleanup.

## Important APIs/Data Structures
- `struct mlx5e_psp_fs` owns TX and RX PSP flow-steering state for one mlx5e private context.
- `struct mlx5e_accel_fs_psp` stores RX protocol tables and counters for normal, auth-fail, frame-error, and bad drops.
- `struct mlx5e_accel_fs_psp_prot` stores one IPv4 or IPv6 UDP PSP RX table, miss/default rules, modify-header action, error table, destination, refcount, and mutex.
- `struct mlx5e_psp_tx` stores TX namespace, table/group/rule, counter, refcount, and mutex.
- Public table functions are `mlx5_accel_psp_fs_init_rx_tables()`, `mlx5_accel_psp_fs_cleanup_rx_tables()`, `mlx5_accel_psp_fs_init_tx_tables()`, and `mlx5_accel_psp_fs_cleanup_tx_tables()`.
- PSP subsystem callbacks include SPI allocation, TX key add/delete, key rotation, config, and stats.

## Control Flow
Initialization checks PSP crypto capability and required SWP checksum/LSO capabilities, allocates `struct mlx5e_psp`, initializes TX flow-steering state in the egress IPsec namespace, initializes RX flow-steering counters and protocol state, and stores the object in `priv->psp`. Registration advertises supported PSP versions to the PSP core, including AES-GCM-256 only when firmware supports both encrypt and decrypt.

RX table setup creates per-IPv4/IPv6 UDP tables for the default PSP UDP port, modifies metadata register B to set PSP marker bits, applies crypto decrypt action, forwards to an error table, and wires TTC traffic types to those tables. The error table copies PSP syndrome bits into metadata for successful packets, forwards them to the original default destination with a counter, and drops/counts auth, trailer, and miscellaneous failures.

TX table setup creates a PSP UDP default-port rule in the egress namespace with crypto encrypt and count actions. PSP association add creates a firmware encryption key and stores its id in association driver data; delete destroys the key. SPI allocation uses a firmware PSP_GEN_SPI command. Key rotation issues PSP_ROTATE_KEY. Stats query reads flow counters and the TX software drop counter.

## Dependencies
The file depends on mlx5 flow-steering APIs, TTC forwarding, modify-header actions, flow counters, PSP firmware commands, mlx5 crypto key helpers, PSP core registration APIs, `psp.h`, `fs_core.h`, and PSP protocol constants such as `PSP_DEFAULT_UDP_PORT`.

## Integration Points
`psp.h` declares lifecycle and table APIs. `psp_rxtx.c` consumes association driver data created here as TX key metadata and relies on RX metadata marker/syndrome bits programmed here. RX/TX queue setup calls the table init/cleanup functions when PSP is active. The kernel PSP core calls `mlx5_psp_ops` for associations, SPI allocation, rotation, and stats.

## Risks
Metadata layout is shared with `psp_rxtx.h`; marker and syndrome bit positions must match modify-header actions exactly. RX/TX table refcounts and mutexes must balance across setup/teardown, and cleanup warns if refcounts remain. Association driver storage is configured as `sizeof(u32)` while the local helper type wraps a `u32`; this layout must stay compatible with datapath casts. Error table `max_fte` and group sizing must cover all installed rules. PSP is silently unavailable if any SWP capability is missing.

## Test/Build Signals
Build signals include `CONFIG_MLX5_EN_PSP`, PSP core headers, firmware PSP command layouts, and egress IPsec flow namespace support. Runtime signals include PSP device registration, successful RX/TX table creation and TTC rewiring, generated SPI/key material, TX key count increments/decrements, key rotation command success, RX counters for decrypt/auth/frame/drop paths, TX counters for encrypted traffic, and clean cleanup with zero TX keys.
