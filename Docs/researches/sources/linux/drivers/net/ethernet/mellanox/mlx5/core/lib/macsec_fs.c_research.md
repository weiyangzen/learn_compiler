# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.c

## Purpose
This file implements mlx5 MACsec flow-steering offload. It builds the transmit and receive MACsec steering pipelines, allocates per-SA flow rules, maps MACsec SCI/fs_id values to hardware metadata, maintains MACsec counters, and integrates optional RoCE-over-MACsec steering.

## Important APIs/Data Structures
Key public APIs are `mlx5_macsec_fs_init`, `mlx5_macsec_fs_cleanup`, `mlx5_macsec_fs_add_rule`, `mlx5_macsec_fs_del_rule`, `mlx5_macsec_fs_get_stats_fill`, `mlx5_macsec_fs_get_stats`, and `mlx5_macsec_fs_get_fs_id_from_hashtable`. RoCE helpers exported from this file are `mlx5_macsec_add_roce_rule`, `mlx5_macsec_del_roce_rule`, `mlx5_macsec_add_roce_sa_rules`, and `mlx5_macsec_del_roce_sa_rules`.

The central object is `struct mlx5_macsec_fs`, which owns the mlx5 core device, TX/RX steering state, counters, an SCI rhashtable for TX, an fs_id rhashtable for RX, and a list of MACsec netdev-specific xarrays. `struct mlx5_macsec_tx` and `struct mlx5_macsec_rx` hold direction-specific tables and rules. `struct mlx5_macsec_tables` wraps crypto/check flow tables, groups, miss rules, counters, and refcounts. Per-rule state lives in `struct mlx5_macsec_tx_rule`, `struct mlx5_macsec_rx_rule`, and the `union mlx5_macsec_rule` returned to callers.

## Control Flow
Initialization allocates `mlx5_macsec_fs`, initializes the SCI and fs_id rhashtables, creates TX/RX counter objects, initializes the TX ida, and initializes the device MACsec notifier head. Flow tables are lazy: `macsec_fs_tx_ft_get` and `macsec_fs_rx_ft_get` create hardware tables on first SA insertion and bump refcounts; the matching put paths destroy tables when the last SA is removed.

TX rule creation builds a MACsec SecTAG reformat buffer from `macsec_context`, allocates an ADD_MACSEC packet reformat object, allocates a small fs_id from the TX ida, programs metadata-reg-a match and crypto object fields, then adds a crypto rule forwarding to the TX check table. TX tables contain a crypto table with MKE, SA, and default groups, an MKE allow rule, a default allow miss rule, and a check table that allows successful encryption while counting and drops/counts failures.

RX rule creation sets metadata-reg-b to a MACsec marker plus fs_id, programs one rule matching packets with SCI and optionally a second rule matching packets without SCI when the SCI uses the default ES port, forwards decrypted packets to the RX check table, and records the fs_id for datapath lookup. RX check-table setup creates decap rules for SecTAG with and without SCI, counts good packets, drops/counts failures, and optionally forwards RoCE packets through extra tables.

RoCE integration creates separate RDMA TX/RX flow tables when capabilities allow it. TX RoCE rules match source IP, set metadata-reg-a with the MACsec fs_id, and jump to the MACsec crypto table. RX RoCE rules match destination IP and metadata copied from NIC RX MACsec processing, allowing only packets associated with a known fs_id.

## Dependencies
The implementation depends on mlx5 flow steering (`mlx5_create_flow_table`, flow groups, rules, counters, modify headers, packet reformat), MACsec core structures from `<net/macsec.h>`, mlx5 MACsec capability helpers, xarray, rhashtable, ida, RCU lookups, and blocking notifier chains. It also uses Ethernet, VLAN, IPv4/IPv6 socket address handling, and RoCE UDP constants.

## Integration Points
MACsec offload setup code calls the public add/delete APIs when Linux MACsec SAs are offloaded. The header exposes metadata encoding helpers used by datapath users to identify MACsec RX metadata. RoCE code listens to the device MACsec notifier chain and can add/delete RoCE steering rules as SAs or GIDs change. Stats consumers call the counter-fill API to query mlx5 flow counters.

## Risks
The file has many staged hardware resources; error unwinding must destroy rules, packet reformat objects, modify headers, groups, and tables in the reverse order. TX fs_id space is limited to 16 supported interfaces, so exhaustion is a realistic failure mode. RX hash refcounting and xarray deletion must stay consistent with rhashtable removal so datapath lookups do not observe stale SAs. RoCE support is capability-gated, and mismatched namespace/table availability can partially initialize nested resources. Cleanup logs and refuses to free TX/RX state if table refcounts are nonzero.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_MACSEC` and mlx5 flow-steering/MACsec support. Useful tests are MACsec TX/RX SA add/delete cycles, encrypted and dropped packet counter checks, VLAN MACsec TX reformat offset validation, RX with and without SCI, fs_id hashtable lookup, RoCE GID add/delete with MACsec SAs present, capability-disabled RoCE paths, and fault injection through each resource-allocation failure branch.
