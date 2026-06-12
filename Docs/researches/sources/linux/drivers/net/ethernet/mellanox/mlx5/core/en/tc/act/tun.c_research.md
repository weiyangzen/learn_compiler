# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/tun.c

## Purpose
Implements tunnel encapsulation and decapsulation action parsing for mlx5e TC offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_tun_encap` and `mlx5e_tc_act_tun_decap`. Encapsulation validation delegates tunnel device checks, and parsing stores tunnel information in parse state. Decap parsing marks decap state and updates flow attributes.

## Control Flow
Tunnel encap records metadata that a following mirred action consumes to create an encapsulated destination. Tunnel decap sets decapsulation action bits and parse-state flags used by goto, sample, and restore handling.

## Dependencies
Includes `act.h`, `en/tc_tun_encap.h`, and `en/tc_priv.h`. Depends on TC tunnel info, mlx5 tunnel encap helpers, and flow attribute action bits.

## Integration Points
Composes directly with `mirred.c` for encap forwarding and with `goto.c`/sample/post-action logic for decap continuation. Registered in FDB action dispatch.

## Risks
Encap state is order-dependent and must be consumed by a forwarding action. Decap plus later chain or sample actions requires restore metadata; unsupported combinations must be rejected elsewhere.

## Test/Build Signals
Build requires tunnel encap helper symbols. Runtime signals include tunnel_key set/release offloads, encapsulated mirred output, decap flows, and extack rejection for invalid ordering.
