# Research: sources/linux/drivers/net/ethernet/sfc/siena/filter.h

## Purpose

`filter.h` defines the generic hardware filter specification used by the Siena/SFC driver. It gives common code and hardware-specific implementations a shared way to describe RX and TX filters by match fields, priority, flags, queue target, RSS context, VLAN IDs, MAC addresses, IP tuple values, and encapsulation type. The file is a small inline API for constructing `struct efx_filter_spec` instances before a NIC-specific backend, such as the Falcon/Siena filter code in `farch.c`, translates them into hardware table entries.

## Important APIs and Data Structures

- `enum efx_filter_match_flags` names the fields a filter can match: remote/local hosts, remote/local MACs, remote/local ports, EtherType, inner/outer VLAN IDs, IP protocol, local MAC I/G bit, and encapsulation type.
- `enum efx_filter_priority` defines software replacement priority: `EFX_FILTER_PRI_HINT`, `EFX_FILTER_PRI_AUTO`, `EFX_FILTER_PRI_MANUAL`, and `EFX_FILTER_PRI_REQUIRED`.
- `enum efx_filter_flags` marks behavior and direction: RX RSS, RX scatter, override of an automatic RX filter, RX filter, and TX filter.
- `enum efx_encap_type` defines no encapsulation plus VXLAN, NVGRE, GENEVE, and an IPv6 outer-frame flag. The type bits are masked by `EFX_ENCAP_TYPES_MASK`.
- `struct efx_filter_spec` is the primary data structure. It stores bitfield metadata (`match_flags`, `priority`, `flags`, `dmaq_id`), `rss_context`, VLAN IDs, MACs, EtherType, protocol, local/remote IPv4 or IPv6 host arrays, ports, and `encap_type`.
- Initializers:
  - `efx_filter_init_rx()` clears the spec, sets priority, `EFX_FILTER_FLAG_RX`, caller-supplied RX flags, default RSS context 0, and RX queue/drop target.
  - `efx_filter_init_tx()` clears the spec, sets required priority, `EFX_FILTER_FLAG_TX`, and TX queue target.
- Match setters:
  - `efx_filter_set_ipv4_local()` sets IPv4 local host/protocol/port matching.
  - `efx_filter_set_ipv4_full()` sets IPv4 local and remote host/protocol/port matching.
  - `efx_filter_set_eth_local()` sets local MAC and/or outer VLAN match, rejecting an empty match.
  - `efx_filter_set_uc_def()` and `efx_filter_set_mc_def()` describe default unicast and multicast/broadcast handling via the local MAC I/G bit.
  - `efx_filter_set_encap_type()` and `efx_filter_get_encap_type()` manage encapsulation matching.

## Control Flow

The expected flow is: callers initialise a spec with either `efx_filter_init_rx()` or `efx_filter_init_tx()`, then call one or more setters to populate `match_flags` and corresponding data fields. Hardware-specific code later validates the combination, applies priority/replacement policy, and programs or removes the hardware filter.

The IPv4 setters always add EtherType and IP protocol match flags and store `ETH_P_IP` in network byte order. The full-tuple setter additionally records remote host and remote port. The Ethernet setter returns `-EINVAL` if both VLAN and address are unspecified, because that would not describe any useful match. Default unicast/multicast setters match on the I/G bit; multicast default sets `loc_mac[0]` to 1 to distinguish it from unicast default.

## Dependencies

- Linux type and Ethernet definitions: `<linux/types.h>`, `<linux/if_ether.h>`, and byte-order helpers.
- The inline setters use helpers/macros such as `memset()`, `htons()`, and `ether_addr_copy()`.
- Hardware backends depend on the precise field semantics. For the listed source set, `farch.c` consumes `struct efx_filter_spec`, `EFX_FILTER_MATCH_*`, `EFX_FILTER_PRI_*`, `EFX_FILTER_FLAG_*`, and default/drop constants.

## Integration Points

- `farch.c` converts generic specs to `struct efx_farch_filter_spec` in `efx_farch_filter_from_gen_spec()` and converts them back in `efx_farch_filter_to_gen_spec()`.
- Network receive mode, NFC/ethtool filter management, SR-IOV/user-level networking, RFS acceleration, and automatic driver address-list programming can all use this generic contract before handing specs to NIC-specific insert/remove/get APIs.
- `EFX_FILTER_RX_DMAQ_ID_DROP` lets RX filters target drop behavior instead of a receive queue where supported by the backend.

## Risks

- The structure uses packed bitfields for metadata and fixed-size arrays for IPv6-capable hosts, while Falcon/Siena code only supports a subset. A valid generic spec can still be rejected by a specific backend with `-EPROTONOSUPPORT` or `-EINVAL`.
- Callers must initialise with the provided init helpers. Reusing an uninitialised or partially initialised `struct efx_filter_spec` can leave stale match data that backends may interpret.
- Endianness is part of the API: VLAN IDs, EtherType, IP addresses, and ports are stored in network byte order. Backend conversion bugs can invert tuple semantics.
- Encapsulation helpers are generic, but the Falcon/Siena backend in the listed files does not implement encapsulated matching, so callers must not assume every match flag is supported on this hardware.

## Test and Build Signals

- Build signals are mostly compile-time: all users must agree on enum names, bitfield widths, and the `struct efx_filter_spec` layout.
- Unit-level tests can validate that each setter produces the expected `match_flags`, byte-order fields, and error return for empty Ethernet matches.
- Integration tests should insert, query, replace, and remove RX/TX filters through a NIC backend, covering IPv4 local/full, MAC with and without VLAN, default unicast/multicast, priority replacement, RSS/scatter flags, and unsupported combinations.
