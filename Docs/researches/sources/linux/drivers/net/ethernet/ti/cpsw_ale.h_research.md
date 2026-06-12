# Research: sources/linux/drivers/net/ethernet/ti/cpsw_ale.h

## Purpose
`cpsw_ale.h` defines the public contract for the CPSW Address Lookup Engine. It exposes creation parameters, ALE state, control IDs, port state constants, entry flags, port masks, multicast states, table sizing constants, and the exported ALE manipulation APIs used by CPSW front-end drivers and shared helpers.

## Important APIs/Data Structures
- `struct cpsw_ale_params` passes device, MMIO base, ageout, table/policer/port counts, NU-switch flag, regmap fields, device ID, and bus frequency into `cpsw_ale_create`.
- `enum ale_fields` names regmap-field indexes for version, status, policer, and thread/classifier registers.
- `struct cpsw_ale` stores parameters, aging timer, regmap/fields, feature-derived sizes, host-port untag bitmap, and selected VLAN entry layout.
- `enum cpsw_ale_control` names global and per-port controls used through `cpsw_ale_control_get/set`.
- `enum cpsw_ale_port_state` maps disabled, blocked, learning, and forwarding states.
- Entry flags `ALE_SECURE`, `ALE_BLOCKED`, `ALE_SUPER`, and `ALE_VLAN` annotate unicast/multicast programming.
- Port masks and multicast state constants define common ALE table values.

## Control Flow
- The header has no executable control flow beyond the inline `cpsw_ale_get_vlan_p0_untag`, which tests whether the host port should receive a VID untagged.
- Consumers call `cpsw_ale_create`, then `cpsw_ale_start/stop`, then mutate entries and controls through exported APIs.
- VLAN add/delete helpers update both ALE hardware and the host-port untag bitmap read by RX VLAN handling.

## Dependencies
- Forward-declares `struct reg_fields`, `struct ale_entry_fld`, and `struct regmap`; concrete definitions are in `cpsw_ale.c` and Linux headers.
- Uses Linux bit macros, VLAN constants, device types, and MMIO pointer types through included or transitive kernel headers in consumers.
- Consumed by all major listed CPSW implementation files.

## Integration Points
- `cpsw_priv.h` embeds `struct cpsw_ale *ale` in `struct cpsw_common`.
- `cpsw.c` and `cpsw_new.c` program host/slave forwarding, dual-EMAC VLANs, multicast, promiscuous, and devlink switch mode through this API.
- `cpsw_switchdev.c` maps bridge VLAN/MDB/FDB/STP events onto ALE calls.
- `cpsw_ethtool.c` uses ALE dump and entry-count APIs for register reporting.
- `cpsw_priv.c` uses ALE controls for timestamp-related slave lookup, VLAN encapsulation, and TC policer rate limits.

## Risks
- Public structs expose internal details such as `fields`, feature widths, and `p0_untag_vid_mask`; accidental external mutation would bypass invariants maintained in `cpsw_ale.c`.
- Control IDs are positional and must stay aligned with `ale_controls[]`; adding enum values without matching implementation entries breaks control get/set.
- The inline `cpsw_ale_get_vlan_p0_untag` assumes `ale` and `p0_untag_vid_mask` are valid.

## Test/Build Signals
- Header users must compile cleanly across legacy and switchdev drivers because this is a shared GPL symbol boundary.
- Tests should verify every exported prototype has exactly one compatible implementation in `cpsw_ale.c`.
- Runtime checks should cover control IDs, VLAN untag bitmap effects, and table dump length as reported by `cpsw_ale_get_num_entries`.
