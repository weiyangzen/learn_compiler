# Research: sources/linux/drivers/net/phy/phy_caps.c

## Purpose
`phy_caps.c` maps ethtool link modes to normalized PHY link capabilities: speed, duplex, interface-derived capability sets, and medium/pair constraints. It provides the shared lookup layer used by phylib when resolving autonegotiation, validating forced settings, clamping max speed, deriving LED speeds, and filtering PHY ports.

## Important APIs/Data Structures
- `static struct link_capabilities link_caps[__LINK_CAPA_MAX]`: speed/duplex capability table populated with corresponding ethtool linkmode bits at init.
- `speed_duplex_to_capa()`: converts `SPEED_*` plus `DUPLEX_*` to a `LINK_CAPA_*` index.
- Lookup helpers: `phy_caps_lookup_by_linkmode()`, `phy_caps_lookup_by_linkmode_rev()`, and exported `phy_caps_lookup()`.
- Conversion/filter helpers: `phy_caps_speeds()`, `phy_caps_linkmode_max_speed()`, `phy_caps_valid()`, `phy_caps_linkmodes()`, `phy_caps_from_interface()`, `phy_caps_medium_get_supported()`, and `phy_caps_mediums_from_linkmodes()`.
- External data source: `link_mode_params[]` from ethtool common code.

## Control Flow
`phy_caps_init()` runs during phylib initialization. It iterates every ethtool link mode, validates pair counts, converts speed/duplex into a capability bucket, and sets the linkmode bit in that bucket. Unknown non-`SPEED_UNKNOWN` speeds fail initialization so the capability table cannot silently drift from ethtool definitions.

Lookup helpers walk the `link_caps` array either descending or ascending by speed. Descending lookup returns the fastest common capability; ascending lookup returns the slowest common capability and can ignore half-duplex entries for speed-down logic. `phy_caps_lookup()` supports exact matching or fallback to a compatible lower/default capability when forced settings need sanitization.

Interface conversion maps `phy_interface_t` values to `LINK_CAPA_*` bitfields. Medium helpers use `link_mode_params[]` to select link modes matching an ethtool medium and pair count, or to derive all media represented by a linkmode mask.

## Dependencies
- Linux ethtool link mode definitions, `linkmode` bitmap helpers, and `struct link_mode_info`.
- Public PHY constants for `SPEED_*`, `DUPLEX_*`, `phy_interface_t`, and ethtool medium identifiers.
- Local `phy-caps.h` defines `struct link_capabilities`, `LINK_CAPA_*`, and exported prototypes.

## Integration Points
- `phy-core.c` uses this file for max-speed clamping, autonegotiation resolution, downshift detection, and interface capability conversion.
- `phy.c` uses it for supported-speed enumeration and speed/duplex validation.
- `phy_device.c` uses medium derivation when creating default ports.
- `phy_port.c` uses medium and interface mapping to calculate per-port supported link modes.

## Risks
- Any new ethtool speed/duplex mode must be represented in `LINK_CAPA_*`; otherwise `phy_caps_init()` can fail or callers can miss valid modes.
- `phy_caps_lookup()` fallback behavior is intentionally permissive for sanitization, so callers needing exact forced mode support must pass `exact=true`.
- Medium/pair filtering depends on accurate `link_mode_params[]` metadata; bad pair counts or medium flags can overexpose or hide port capabilities.
- Interface-to-capability mappings require maintenance as new `phy_interface_t` values are added.

## Test/Build Signals
- `phy_init()` fails if `phy_caps_init()` returns `-EINVAL`, making table drift visible at boot/module load.
- Good tests validate fastest and slowest lookup ordering, exact vs non-exact matching, max-speed pruning, interface-derived masks, and BaseT pair filtering.
- Build signals are mostly compile-time enum coverage and runtime init validation rather than optional config branches.
