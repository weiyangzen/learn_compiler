# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.c

## Purpose
Manages mlx5e TC internal ports, mapping OVS/internal netdev ifindexes to metadata and flow-source values for eswitch steering.

## Important APIs and Data Structures
Defines `struct mlx5e_tc_int_port` with type, ifindex, metadata, flow source, and ref/list state, plus `struct mlx5e_tc_int_port_priv` with mapping state and locks. Exports support checks, init/cleanup, get/put, metadata getters, and flow source getters.

## Control Flow
Support checks validate required eswitch/register capabilities. Internal-port acquisition looks up or creates a port for `(ifindex,type)`, allocates metadata through the mapping pool, installs receive steering for representor RX where needed, and increments refs. Put decrements refs and destroys metadata/rules on last use. Rep RX init/cleanup wires representor receive paths to internal-port metadata.

## Dependencies
Includes mlx5 flow steering, mapping, internal-port header, en/representor/TC headers. Depends on mapping pools, eswitch representors, flow rules, and metadata register conventions.

## Integration Points
Used by mirred and redirect-ingress action parsing to represent OVS internal ports in hardware. Flow matching later uses metadata and flow source returned by this module.

## Risks
Metadata allocation and flow-rule cleanup must be refcount-correct. Ifindex reuse can be hazardous if stale internal ports survive. Feature support is capability-gated; callers must handle unsupported configurations.

## Test/Build Signals
Build requires eswitch and mapping symbols. Runtime signals include OVS internal-port redirect offload, metadata match correctness, refcount cleanup after rule deletion, and no leaked mapping IDs.
