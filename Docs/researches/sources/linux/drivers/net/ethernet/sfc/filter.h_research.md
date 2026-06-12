# Research: sources/linux/drivers/net/ethernet/sfc/filter.h

## Purpose
Defines the shared SFC hardware filter specification format and inline builders for RX/TX filters, IPv4/IPv6 tuple filters, Ethernet/VLAN filters, default unicast/multicast filters, vport overrides, and encapsulation matching.

## Important APIs/data structures
- `enum efx_filter_match_flags` identifies which packet fields participate in a match.
- `enum efx_filter_priority` defines replacement priority classes from hint to required.
- `enum efx_filter_flags` marks RX/TX direction, RSS, scatter, auto override, and vport usage.
- `enum efx_encap_type` encodes VXLAN, NVGRE, Geneve, and IPv6 outer-frame flag.
- `struct efx_filter_spec` is the core filter descriptor with match flags, priority, queue/vport IDs, VLANs, MACs, ether type, IP protocol, hosts, ports, and encapsulation type.
- Inline helpers include `efx_filter_init_rx()`, `efx_filter_init_tx()`, `efx_filter_set_ipv4_local()`, `efx_filter_set_ipv6_local()`, `efx_filter_set_ipv4_full()`, `efx_filter_set_eth_local()`, `efx_filter_set_uc_def()`, `efx_filter_set_mc_def()`, `efx_filter_set_vport_id()`, and encapsulation accessors.

## Control flow
Callers first zero and initialize a spec with an RX or TX initializer. Setter helpers then OR the relevant match flags and populate protocol fields in network byte order. Ethernet local matching rejects an empty `(VID unspecified, MAC null)` request. Default unicast and multicast filters set local MAC I/G matching, with multicast forcing the low bit in `loc_mac[0]`.

## Dependencies
- Linux types, Ethernet constants, IPv6 address type, byte-order helpers, and `ether_addr_copy()`.
- Consumed by hardware-specific filter table implementations and RX steering code.

## Integration points
- Falcon RX RFS code builds `struct ef4_filter_spec`/compatible specs from flow dissector output.
- NIC filter implementations interpret `match_flags`, `priority`, and `flags` to program firmware or hardware filter tables.
- MAE and TC offload code share `enum efx_encap_type` values for encapsulation capability checks and filter matching.

## Risks
- `struct efx_filter_spec` uses bitfields and a compact layout; ABI assumptions must remain internal to the driver and compiler environment.
- Setters do not clear conflicting prior state, so callers should initialize once and build monotonically.
- Only some match-flag combinations are supported on a given NIC; this header describes the generic shape but does not validate hardware support.
- `EFX_FILTER_RX_DMAQ_ID_DROP` uses a sentinel queue value; callers must not confuse it with a real queue.

## Test/build signals
- Compile-time checking verifies inline helper use and enum availability.
- Runtime signals come from filter insertion success/failure in NIC-specific code and RFS/default-filter behavior.
