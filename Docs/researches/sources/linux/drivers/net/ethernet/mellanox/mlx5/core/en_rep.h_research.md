# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_rep.h

## Purpose

`en_rep.h` declares the public representor-facing mlx5e data structures and function prototypes used by `en_rep.c`, representor TC, neighbor, tunnel, bonding, and common Ethernet code. It is compiled differently depending on `CONFIG_MLX5_ESWITCH`: with eswitch support it exposes full representor state and APIs; without eswitch support it provides small stubs so common code can compile without representor functionality.

## Important APIs and Data Structures

- `extern const struct mlx5e_rx_handlers mlx5e_rx_handlers_rep` advertises representor RX handler operations to profile definitions.
- `struct mlx5e_neigh_update_table` owns neighbor-update tracking for representor encapsulation: an `rhashtable`, an iteration list, an encapsulation mutex, a netevent notifier, delayed stats work, and a minimum update interval.
- `struct mlx5_rep_uplink_priv` is uplink-representor-only private state. It stores indirect TC block callback private data, tunnel entropy, unready-flow list and reoffload work, tunnel mapping contexts, post-action/connection-tracking/psample handles, bonding, tunnel encapsulation state, internal port support, flow meters, action stats, and MPESW work.
- `struct mlx5e_rep_priv` is the main per-representor state attached to `mlx5_eswitch_rep::rep_data[REP_ETH].priv`. It links to the eswitch rep and netdev, owns neighbor-update state, root flow table, vport RX rule, vport SQ forwarding list, uplink private block, previous VF stats, optional meta tunnel send-to-vport rule, TC hash table, and vNIC devlink reporter.
- `mlx5e_rep_to_rep_priv()` is a helper that retrieves `struct mlx5e_rep_priv` from an eswitch representor.
- `struct mlx5e_neigh` identifies an IPv4 or IPv6 neighbor destination plus address family.
- `struct mlx5e_neigh_hash_entry` stores neighbor offload state: hash node, neighbor key, owning mlx5e priv, neighbor netdev, list linkage, encapsulation list and spinlock, refcount, last reported offloaded-use timestamp, and RCU cleanup.
- The encapsulation flag enum defines `MLX5_ENCAP_ENTRY_VALID`, `MLX5_REFORMAT_DECAP`, and `MLX5_ENCAP_ENTRY_NO_ROUTE`.
- `struct mlx5e_decap_key` and `struct mlx5e_decap_entry` model decapsulation entries keyed by Ethernet header, with flow list, hash linkage, refcount, completion result, packet reformat object, and RCU cleanup.
- `struct mlx5e_mpls_info` stores label, traffic class, bottom-of-stack, and TTL for MPLS encapsulation.
- `struct mlx5e_encap_entry` models a tunnel/MPLS encapsulation object: attached neighbor entry, neighbor encap list node, global encap hash node, dependent flows, route list, packet reformat object, tunnel info, MPLS metadata, destination MAC, output device, route ifindex, tunnel ops pointer, reformat type, flags, generated encapsulation header and size, refcount, completion result, and RCU cleanup.
- `struct mlx5e_rep_sq_peer` and `struct mlx5e_rep_sq` support representor SQ-to-vport forwarding rule tracking, including the local send-to-vport rule, peer xarray, SQ number, and list node.
- Function prototypes expose representor driver registration, bonding, offload stats, uplink detection, channel forwarding activation, neighbor stats work queueing, and netdev-type checks.

## Control Flow

With `CONFIG_MLX5_ESWITCH`, common mlx5e code can call `mlx5e_rep_init()` during Ethernet driver initialization and `mlx5e_rep_cleanup()` during cleanup. Representor implementation code allocates `struct mlx5e_rep_priv`, stores it in eswitch representor data, then uses the header helper to recover it from callbacks and netdev profile paths.

Representor TX/offload flows share state through this header. TC and neighbor code create or look up `mlx5e_neigh_hash_entry` objects in `mlx5e_neigh_update_table`, attach `mlx5e_encap_entry` objects to neighbor encap lists, and use refcounts plus RCU to delay destruction while notifications and flow updates are in progress. Decapsulation and encapsulation entries include completions and result fields, indicating asynchronous hardware reformat creation flows can wait for readiness.

Uplink representor setup fills `mlx5_rep_uplink_priv` with TC, tunnel, connection tracking, bonding, internal-port, meter, and stats helpers. Regular vport representors leave this block unused except as embedded storage in `mlx5e_rep_priv`. Channel activation uses `vport_sqs_list` and `struct mlx5e_rep_sq` entries declared here to install and later remove send-to-vport rules.

Without `CONFIG_MLX5_ESWITCH`, the header substitutes no-op or unsupported inline helpers: representor detection returns false, channel activation/deactivation are empty, init returns success, cleanup does nothing, offload stats are unavailable, and `mlx5e_is_vport_rep()` still reduces to manager-plus-private-data detection. This lets shared `en_main.c` code call representor hooks without preprocessor branches at every call site.

## Dependencies

The header depends on Linux tunnel, rhashtable, mutex, list, spinlock, refcount, completion, RCU, netdevice, notifier, and workqueue types. Local dependencies are `eswitch.h`, `en.h`, and `lib/port_tun.h`, which provide eswitch representor types, mlx5e private/netdev structures, TC/tunnel helpers, and hardware flow/reformat types. It forward-declares several subsystem-private types to avoid pulling full TC, bonding, internal-port, post-action, meter, psample, and action-stat definitions into every includer.

## Integration Points

- `en_rep.c` consumes nearly every structure in this header for representor loading, profile state, SQ forwarding, uplink private initialization, offload stats, and channel activation.
- `en_main.c` includes this header to call representor registration, test vport/uplink representor state, and invoke representor channel activation/deactivation from common channel lifecycle code.
- Representor TC, neighbor, tunnel, bridge, bonding, and internal-port modules use the neighbor table, encap/decap entries, uplink private state, and function prototypes declared here.
- Devlink health reporting stores the per-representor reporter pointer in `mlx5e_rep_priv`.
- Bonding and multipath/eswitch update flows integrate through `mlx5e_rep_bond_*()` and `mlx5e_rep_bond_update()` prototypes.

## Risks

- `mlx5e_rep_priv` embeds broad uplink-only state even for non-uplink representors. Callers must consistently gate access with `mlx5e_is_uplink_rep()` or vport checks.
- Neighbor and encapsulation structures combine `rhashtable`, list iteration, mutexes, spinlocks, refcounts, completions, and RCU. Lifetime bugs can cause use-after-free during netevent notifications or TC flow reoffload.
- The header exposes many subsystem pointers as opaque forward declarations. Type safety is limited at this boundary, so ownership and cleanup sequencing depend on implementation discipline in the corresponding modules.
- The non-eswitch stubs allow common code to compile but can hide missing runtime functionality if a caller expects representor behavior without checking configuration.
- `mlx5e_is_vport_rep()` is based on eswitch-manager state plus `priv->ppriv`, not netdev ops. During profile transitions, stale or partially initialized `ppriv` could misclassify a netdev if cleanup ordering is wrong.
- Encapsulation flags store several state bits in a `u8`; additions need to avoid bit exhaustion and must preserve existing semantics for valid/no-route/decap handling.

## Test and Build Signals

- Build with `CONFIG_MLX5_ESWITCH=y/m` to validate all structure declarations and prototypes against representor, TC, neighbor, bridge, and bonding implementations.
- Build with `CONFIG_MLX5_ESWITCH` disabled to validate the stub path used by common mlx5e code.
- Static analysis should focus on refcount/RCU/list lifetime around `mlx5e_neigh_hash_entry`, `mlx5e_encap_entry`, and `mlx5e_decap_entry`.
- Runtime signals include representor creation/destruction, uplink profile switching, neighbor update notifications, encapsulation offload and no-route recovery, decapsulation reformat creation, SQ forwarding rule cleanup, and devlink reporter lifetime.
- Integration tests should exercise both `mlx5e_eswitch_vf_rep()` and `mlx5e_eswitch_uplink_rep()` classification, plus behavior when eswitch support is absent.
