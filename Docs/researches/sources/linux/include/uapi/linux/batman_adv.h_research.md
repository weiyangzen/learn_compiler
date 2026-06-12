# Research: sources/linux/include/uapi/linux/batman_adv.h

## Purpose
`batman_adv.h` defines the public generic-netlink and rtnetlink ABI for configuring and observing B.A.T.M.A.N. advanced mesh interfaces. It exposes netlink family/group names, translation-table flags, multicast state flags, gateway modes, netlink attributes, netlink commands, throughput-meter result codes, and link-creation attributes.

## Important APIs/data structures
- Netlink names:
  - `BATADV_NL_NAME` is the generic-netlink family name.
  - `BATADV_NL_MCAST_GROUP_CONFIG` and `BATADV_NL_MCAST_GROUP_TPMETER` name multicast groups.
- Flags and modes:
  - `enum batadv_tt_client_flags` defines remote and local translation-table client flags.
  - `enum batadv_mcast_flags_priv` describes local multicast bridge/querier state.
  - `enum batadv_gw_modes` distinguishes disabled, client, and server gateway operation.
- Generic-netlink attributes:
  - `enum batadv_nl_attrs` covers mesh identity, hard-interface identity, originator/neighbour entries, throughput-meter fields, translation-table fields, gateway bandwidth, feature toggles, multicast configuration, VLAN IDs, isolation mark/mask, and timing/throughput parameters.
  - `NUM_BATADV_ATTR` and `BATADV_ATTR_MAX` expose bounds for policy tables and user-space validation.
- Generic-netlink commands:
  - `enum batadv_nl_commands` includes mesh get/set, hard-interface get/set, throughput meter start/cancel, routing algorithm listing, table dumps, originator/neighbour/gateway queries, bridge-loop-avoidance queries, DAT cache queries, multicast flag queries, and VLAN get/set.
  - `BATADV_CMD_MAX` exposes the highest command number.
- Throughput-meter reasons:
  - `enum batadv_tp_meter_reason` distinguishes successful completion/cancel from error states at and above 128.
- rtnetlink attributes:
  - `enum batadv_ifla_attrs` currently exposes `IFLA_BATADV_ALGO_NAME` for batman-adv net-device creation.
  - `IFLA_BATADV_MAX` bounds nested rtnetlink attributes.

## Control flow
This header contains no runtime logic but defines netlink request and dump flow:
- User space opens the `batadv` generic-netlink family and sends a command from `batadv_nl_commands`.
- Requests and replies are encoded as attributes from `batadv_nl_attrs`, using the relevant subset for mesh-level, hard-interface-level, VLAN-level, table-dump, or throughput-meter operations.
- Configuration updates use `BATADV_CMD_SET_MESH`, `BATADV_CMD_SET_HARDIF`, and `BATADV_CMD_SET_VLAN`; observations use `GET_*` commands and multicast groups for asynchronous updates.
- Throughput-meter completion status is returned through `BATADV_ATTR_TPMETER_RESULT`; callers can classify errors using the convention that error reasons start at 128, matching the packet helper in `batadv_packet.h`.
- rtnetlink interface creation consumes nested `IFLA_BATADV_*` attributes to select routing algorithm settings for a new batadv net device.

## Dependencies
- This header intentionally has no includes; it exports integer enum values and string macros only.
- It is semantically paired with batman-adv generic-netlink policy code and with packet definitions in `batadv_packet.h`, but those implementation files are outside this work item.
- User-space consumers need generic-netlink and rtnetlink libraries that understand integer command and attribute identifiers.

## Integration points
- Integrates with the kernel generic-netlink family named `batadv`.
- Integrates with multicast notification subscribers through the `config` and `tpmeter` netlink groups.
- Integrates with rtnetlink link creation/configuration through `IFLA_BATADV_*`.
- Shares concepts with packet-level mesh protocol state, including TT client flags, multicast flags, gateway modes, and throughput-meter result handling.
- Attribute and command comments explicitly remind maintainers to update matching kernel policy tables when adding new values.

## Risks
- Enum ordering is ABI. Inserting values anywhere except the documented append points would renumber later attributes or commands and break existing user-space tools.
- Several attributes are feature-specific booleans or numeric parameters; wrong type policies in matching netlink code can cause silent misconfiguration.
- TT client flags split remote and local meanings by bit range. Propagating local-only flags on the wire or omitting CRC-synchronized remote flags would corrupt mesh state.
- Multicast private flags are undefined unless `BATADV_MCAST_FLAGS_BRIDGED` is set; user-space display tools must account for that.
- Gateway mode values are small positional enums, so text-to-value mappings must stay aligned with this header.

## Test/build signals
- Header compile tests should verify standalone inclusion in C and C++-hostile UAPI contexts because it exports no implementation dependencies.
- Netlink ABI tests should assert `BATADV_ATTR_MAX`, `NUM_BATADV_ATTR`, `BATADV_CMD_MAX`, and `IFLA_BATADV_MAX` values when updating the header.
- User-space smoke tests should issue representative `GET_MESH`, table dump, throughput-meter, and `SET_*` commands and decode attributes by these enum IDs.
- Policy tests in matching kernel code should ensure every appended attribute/command has a corresponding policy and handler update.
