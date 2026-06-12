# Research: sources/linux/drivers/net/ethernet/sfc/siena/ethtool_common.h

## Purpose
`ethtool_common.h` declares shared Siena ethtool helper functions used by the Siena ethtool ops table.

## Important APIs/data structures
The header declares helpers for driver info, message level set, self-test, pause parameters, string set counts and strings, stats, link settings, FEC parameters, RX NFC classification, RSS hash table/key access, RSS hash fields, reset, and module EEPROM/info access.

The function signatures use kernel ethtool structures such as `struct ethtool_drvinfo`, `struct ethtool_test`, `struct ethtool_pauseparam`, `struct ethtool_stats`, `struct ethtool_link_ksettings`, `struct ethtool_fecparam`, `struct ethtool_rxnfc`, `struct ethtool_rxfh_param`, `struct ethtool_rxfh_fields`, `struct ethtool_eeprom`, and `struct ethtool_modinfo`.

## Control flow
The header defines no executable control flow. It separates the ops-table wiring in `ethtool.c` from reusable implementations in `ethtool_common.c`, allowing `ethtool.c` to compose local hardware-specific handlers with common shared ones.

## Dependencies
It depends on `net_driver.h` for driver structures and includes kernel ethtool type declarations indirectly through the compilation units that include it.

## Integration points
`ethtool.c` calls these functions from `efx_siena_ethtool_ops`. `ethtool_common.c` provides the implementations. Other driver files indirectly depend on this header when netdevice registration exposes ethtool operations.

## Risks
Any signature drift between this header and `ethtool_common.c` breaks the Siena build. Changes to kernel ethtool APIs must be reflected here and in `ethtool.c`. Because these functions are user-visible through ethtool, changes can affect diagnostics, stats names/counts, filter behavior, and reset semantics.

## Test/build signals
Compilation validates the declarations against implementations and the ops-table assignments. Runtime validation comes from invoking the corresponding ethtool commands and verifying that strings, stats, self-tests, RSS, RX filters, link settings, FEC, resets, and EEPROM access behave consistently.
