# Research: sources/linux/include/net/eee.h

## Purpose
`eee.h` provides a compact internal representation and conversion helpers for Energy Efficient Ethernet MAC low-power idle configuration.

## Important APIs/data structures
The key structure is `struct eee_config` with `tx_lpi_timer`, `tx_lpi_enabled`, and `eee_enabled`. Helpers are `eeecfg_mac_can_tx_lpi`, `eeecfg_to_eee`, and `eee_to_eeecfg`.

## Control flow
Drivers store internal EEE state in `eee_config`, expose it through ethtool `ethtool_keee`, and check whether MAC TX low-power idle can be enabled by requiring both master EEE enablement and TX LPI enablement.

## Dependencies
It depends on Linux types and the external `struct ethtool_keee` declaration from including contexts.

## Integration points
It integrates MAC driver EEE state with ethtool get/set EEE operations and DSA switch EEE callbacks.

## Risks
The helpers copy only MAC-side fields represented here; callers must handle PHY-advertised EEE capabilities elsewhere. `eee_enabled` is explicitly the master switch.

## Test/build signals
Build coverage comes from ethtool/driver EEE users. Runtime tests should check ethtool EEE get/set, LPI timer preservation, and `eeecfg_mac_can_tx_lpi` gating.
